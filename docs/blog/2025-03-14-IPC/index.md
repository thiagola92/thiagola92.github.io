---
authors: thiagola92
tags: [ipc, interprocess communication, inter-process communication]
---

# IPC

_(Interprocess Communication)_

Existem diversas maneiras de fazer dois processos distintos se comunicarem e
isto torna bem difícil de escolher qual deles utilizar sem antes conhecermos o
mínimo delas.

## Low Level

### File

_Escrever os dados em um arquivo e esperar que outro processo leia o arquivo._

Pode ser estranho por ser muito simples mas acontece que passar dados entre
processos não precisa ser complicado.

!!!note
	Inclusive, é como eu implementei [Mondot](https://github.com/thiagola92/Mondot)
	(GUI para MongoDB).  

Exemplo:

- Processo 1
	- Constantemente verifica se o arquivo possui conteúdo
	- Se notar que possui, exibe o conteúdo na tela e esvazia o arquivo
- Processo 2
	- Constantemente verifica se o arquivo está vazio
	- Se notar que está vazio, escreve conteúdo no arquivo

```C
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int BUFFER_SIZE = 256;

int main(void) {
  FILE *file = fopen("input.txt", "r+");
  char *buffer = (char *)malloc(BUFFER_SIZE);
  int count = 0;

  memset(buffer, 0, BUFFER_SIZE);

  printf("Waiting message\n");

  do {
    fseek(file, 0, SEEK_SET);
    count = fread(buffer, sizeof(char), BUFFER_SIZE, file);
  } while (count == 0);

  printf("Reading message\n\n");

  do {
    printf("%s", buffer);
    count = fread(buffer, sizeof(char), BUFFER_SIZE, file);

    if (count < BUFFER_SIZE) {
      buffer[count] = '\0';
    }

  } while (count != 0);

  printf("\n\nClearing file\n");
  freopen("input.txt", "w", file);
  fclose(file);

  return 0;
}
```

```C
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int BUFFER_SIZE = 256;

int main(void) {
  FILE *file = fopen("../process1/input.txt", "w+");
  char *buffer = (char *)malloc(BUFFER_SIZE);
  int count = 0;

  memset(buffer, 0, BUFFER_SIZE);

  printf("Waiting file to be empty\n");

  do {
    fseek(file, 0, SEEK_SET);
    count = fread(buffer, sizeof(char), BUFFER_SIZE, file);
  } while (count != 0);

  printf("Writing message\n");
  fprintf(file, "Hello world");
  fclose(file);

  return 0;
}
```

Note que neste exemplo eu leio e escrevo no arquivo constantemente, porém isto é
apenas um exemplo!

A realidade é que nós devemos ler ou escrever no arquivo na frequência que
acharmos necessário para nosso programa. Só quero que você entenda que este
método IPC é sobre processos usarem arquivos para interagir uns com os outros.

### File Locking

_Escrever os dados em um arquivo e esperar que outro processo leia o arquivo
**porém respeitando as travas**._

Um grande problema da maneira anterior é dois processos interagirem exatamente
no mesmo momento com o arquivo. Imagine que um processo comece a ler enquanto um
outro não terminou de escrever, isso fará com que ele leia conteúdo incompleto.

A maneira de travar arquivos varia em cada sistema operacional. Por exemplo, no
Linux temos:

- `flock`
- `lockf`
- `fcntl`

Utilizaremos `lockf` para aprimorar o exemplo utilizado para arquivos:

- Processo 1
	- Constantemente:
		- Espera obter a trava para o arquivo
		- Verifica se o arquivo possui conteúdo
		- Libera a trava do arquivo **se ele não tiver**
	- Se notar que possui, exibe o conteúdo na tela, esvazia o arquivo e **libera a trava**
- Processo 2
	- Constantemente:
		- Espera obter a trava para o arquivo
		- Verifica se o arquivo possui conteúdo
		- Libera a trava do arquivo **se ele tiver**
	- Se notar que está vazio, escreve conteúdo no arquivo e **libera a trava**

```C
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

int BUFFER_SIZE = 256;

int main(void) {
  int fd = open("input.txt", O_RDWR);
  char *buffer = (char *)malloc(BUFFER_SIZE);
  int count = 0;

  memset(buffer, 0, BUFFER_SIZE);

  printf("Waiting message\n");

  while (1) {
    lockf(fd, F_LOCK, 0);
    lseek(fd, 0, SEEK_SET);
    count = read(fd, buffer, BUFFER_SIZE);

    if (count != 0) {
        break;
    }

    lockf(fd, F_ULOCK, 0);
  }

  printf("Reading message\n\n");

  do {
    printf("%s", buffer);
    count = read(fd, buffer, BUFFER_SIZE);

    if (count < BUFFER_SIZE) {
      buffer[count] = '\0';
    }

  } while (count != 0);

  printf("\n\nClearing file\n");
  ftruncate(fd, 0);
  lockf(fd, F_ULOCK, 0);
  close(fd);

  return 0;
}
```

```C
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

int BUFFER_SIZE = 256;

char* MESSAGE = "Hello world";

int main(void) {
  int fd = open("input.txt", O_RDWR);
  char *buffer = (char *)malloc(BUFFER_SIZE);
  int count = 0;

  memset(buffer, 0, BUFFER_SIZE);

  printf("Waiting file to be empty\n");

  while (1) {
    lockf(fd, F_LOCK, 0);
    lseek(fd, 0, SEEK_SET);
    count = read(fd, buffer, BUFFER_SIZE);

    if (count == 0) {
        break;
    }

    lockf(fd, F_ULOCK, 0);
  }

  printf("Writing message\n");
  ftruncate(fd, 0);
  lseek(fd, 0, SEEK_SET);
  write(fd, MESSAGE, strlen(MESSAGE));
  lockf(fd, F_ULOCK, 0);
  close(fd);

  return 0;
}
```

### Signal

_Enviar um signal ao processo/thread para uma função tratar_

Diferente de outros IPC, signal não é focado em comunicação no nível de
aplicação, então não é muito utilizado para enviar dados, normalmente apenas
para notificar outro processo da ocorrência de algo.

A melhor maneira de ter uma idéia da utilidade dos signals é vendo o `signal.h`
do sistema operacional. No caso do Linux:

```C title="bits/signum-generic.h"
/* We define here all the signal names listed in POSIX (1003.1-2008);
   as of 1003.1-2013, no additional signals have been added by POSIX.
   We also define here signal names that historically exist in every
   real-world POSIX variant (e.g. SIGWINCH).

   Signals in the 1-15 range are defined with their historical numbers.
   For other signals, we use the BSD numbers.
   There are two unallocated signal numbers in the 1-31 range: 7 and 29.
   Signal number 0 is reserved for use as kill(pid, 0), to test whether
   a process exists without sending it a signal.  */

/* ISO C99 signals.  */
#define	SIGINT		2	/* Interactive attention signal.  */
#define	SIGILL		4	/* Illegal instruction.  */
#define	SIGABRT		6	/* Abnormal termination.  */
#define	SIGFPE		8	/* Erroneous arithmetic operation.  */
#define	SIGSEGV		11	/* Invalid access to storage.  */
#define	SIGTERM		15	/* Termination request.  */

/* Historical signals specified by POSIX. */
#define	SIGHUP		1	/* Hangup.  */
#define	SIGQUIT		3	/* Quit.  */
#define	SIGTRAP		5	/* Trace/breakpoint trap.  */
#define	SIGKILL		9	/* Killed.  */
#define	SIGPIPE		13	/* Broken pipe.  */
#define	SIGALRM		14	/* Alarm clock.  */

/* Archaic names for compatibility.  */
#define	SIGIO		SIGPOLL	/* I/O now possible (4.2 BSD).  */
#define	SIGIOT		SIGABRT	/* IOT instruction, abort() on a PDP-11.  */
#define	SIGCLD		SIGCHLD	/* Old System V name */

/* Not all systems support real-time signals.  bits/signum.h indicates
   that they are supported by overriding __SIGRTMAX to a value greater
   than __SIGRTMIN.  These constants give the kernel-level hard limits,
   but some real-time signals may be used internally by glibc.  Do not
   use these constants in application code; use SIGRTMIN and SIGRTMAX
   (defined in signal.h) instead.  */

/* Include system specific bits.  */
#include <bits/signum-arch.h>
```

```C title="bits/signum-arch.h"
/* Adjustments and additions to the signal number constants for
   most Linux systems.  */

#define SIGSTKFLT	16	/* Stack fault (obsolete).  */
#define SIGPWR		30	/* Power failure imminent.  */

/* Historical signals specified by POSIX. */
#define SIGBUS		 7	/* Bus error.  */
#define SIGSYS		31	/* Bad system call.  */

/* New(er) POSIX signals (1003.1-2008, 1003.1-2013).  */
#define SIGURG		23	/* Urgent data is available at a socket.  */
#define SIGSTOP		19	/* Stop, unblockable.  */
#define SIGTSTP		20	/* Keyboard stop.  */
#define SIGCONT		18	/* Continue.  */
#define SIGCHLD		17	/* Child terminated or stopped.  */
#define SIGTTIN		21	/* Background read from control terminal.  */
#define SIGTTOU		22	/* Background write to control terminal.  */
#define SIGPOLL		29	/* Pollable event occurred (System V).  */
#define SIGXFSZ		25	/* File size limit exceeded.  */
#define SIGXCPU		24	/* CPU time limit exceeded.  */
#define SIGVTALRM	26	/* Virtual timer expired.  */
#define SIGPROF		27	/* Profiling timer expired.  */
#define SIGUSR1		10	/* User-defined signal 1.  */
#define SIGUSR2		12	/* User-defined signal 2.  */

/* Nonstandard signals found in all modern POSIX systems
   (including both BSD and Linux).  */
#define SIGWINCH	28	/* Window size change (4.3 BSD, Sun).  */
```

Por padrão alguns signals já possuem comportamentos pré-definidos. Por exemplo:
`SIGINT`.

!!!info
	Quando executando um programa pelo terminal, se você apertar `Ctrl+C` o signal
	enviado para o processo é o `SIGINT`.  

Fica a sua escolha se você deseja sobreescrever o comportamento de um signal
(caso ele tenha um comportamento padrão).

!!!warning
	Existem dois signals que não podem ter o comportamento sobreescrito: `SIGKILL` e
	`SIGSTOP`.  

Quando um Signal é recebido pelo seu processo, o kernel pausa o fluxo normal do
seu programa para executar a função que você definiu para aquele signal. Caso
você não tenha definido alguma função, o comportamento padrão é executado (o
qual pode ser ignorar o signal).

Signals permitem que você envie um inteiro ou ponteiro junto deles.

No caso de comunicação entre processos, apenas o inteiro costuma ser útil pois
não podemos acessar o espaço de memória de outro processo.

!!!note
	Porém se estivermos utilizando para comunicação entre threads, enviar o endereço
	de um dado específico é bem útil.  

Existem dois signals reservados para o uso da aplicação/usuário: `SIGUSR1` e
`SIGUSR2`. Podemos utiliza-los para a comunicação de nossos processo.

Por exemplo, enviar um número entre processos:

- Processo 1
	- Exibe o PID no terminal
	- Espera em loop pelo signal com o número
	- Encerrar ao receber o número
- Processo 2
	- Lê o PID passado por argumento
	- Envia o número para o processo desejado utilizadno o signal `SIGUSR1`

```C
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

bool loop = true;

// Normally the function would only receive a number as paramter.
// But we setted flag SA_SIGINFO into our sigaction.
void on_user_signal(int signal_number, siginfo_t *signal_info, void *x) {
  printf("Received signal: %d\n", signal_number);
  printf("Together with number: %d\n", signal_info->si_value.sival_int);

  loop = false;
}

int main(void) {
  struct sigaction signal_action;
  signal_action.sa_flags = SA_SIGINFO;
  signal_action.sa_sigaction = on_user_signal;

  // sigaction() is recommended nowadays instead of signal().
  sigaction(SIGUSR1, &signal_action, NULL);

  printf("My PID: %d\n", getpid());
  printf("Waiting signal\n");

  while (loop) {
  }

  return 0;
}
```

```C
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>

int NUMBER = 42;

int main(int argc, char **args) {
  if (argc != 2) {
    printf("Needs to pass PID through arguments\n");
    return 1;
  }

  union sigval signal_value = {NUMBER};
  int pid = atoi(args[1]);

  printf("Sending signal to PID: %d\n", pid);
  printf("Together with number: %d\n", NUMBER);
  sigqueue(pid, SIGUSR1, signal_value);

  return 0;
}
```

### Pipe

_Ler e escrever no pipe de outro processo filho/pai_

!!!warning
	Para entender bem pipe, recomendo entender bem file descriptor (o que eu não
	entendia muito bem).
	
	Recomendação: https://www.youtube.com/watch?v=rW_NV6rf0rM

O conceito de pipes é bem simples, você escreve em um lado do pipe e para alguém
ler do outro lado dele.

Podemos criar um pipe com o comando `pipe()`:

```C
#include <stdio.h>
#include <unistd.h>

int main(void) {
  int file_descriptors[2];

  pipe(file_descriptors);

  printf("Pipe input: %d\n", file_descriptors[0]);
  printf("Pipe output: %d\n", file_descriptors[1]);

  return 0;
}
```

O comando `pipe()` inseri dois file descriptors, um para a entrada do pipe e
outro para a saída do pipe, no nosso array. O comando também retorna -1 em caso
de erro, mas eu irei ignorar tratamentos de erros nesses exemplos.

!!!info
	O que é um file descriptor? É um número inteiro utilizado pelo seu processo para
	pedir ao sistema operacional por acesso a um arquivo. É preciso entender que
	quando você escreve/lê de um arquivo, você na verdade está pedindo para o
	sistema operacional fazer isto para você.
	
	O sistema operacional possue uma tabela com todos os files descriptors de cada
	processo (e outras informações relacionadas ao arquivo).
	
	| processo id | file descriptor | file position | ... |
	| ----------- | --------------- | ------------- | --- |
	| 1034        | 3               | 0             | ... |
	| 567         | 7               | 10            | ... |
	| 3945        | 4               | 4959          | ... |
	| 12034       | 3               | 283           | ... |
	
	Então toda vez que você deseja abrir um arquivo, o sistema operacional te
	entrega um file descriptor. Este file descriptor é como se fosse um ticket que
	permite você pedir ao sistema operacional por interações com aquele arquivo ("Oi
	sistema operacional, eu gostaria de escrever no arquivo relacionado a este
	ticket").  

Começamos com o mínimo de IPC quando utilizando `pipe()` com `fork()`:

```C
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
  char message[3];
  int file_descriptors[2];

  pipe(file_descriptors);

  if (fork()) {
    // Parent
    wait(NULL);
    read(file_descriptors[0], message, 3);
    printf("Message: %s\n", message);
  } else {
    // Child
    write(file_descriptors[1], "hi", 3);
  }

  return 0;
}
```

Cada processo possui seus próprios file descriptors, que por sua vez levam a um
arquivo/pipe/etc. Porém quando fazemos um `fork()`, nossas entradas na tabela de
file descriptors também é clonada.

Por exemplo, vamos supor que o ID do processo pai é 1034 e o filho nasceu com o
ID 1035. Quando o filho nasce, ele herda todos os files descriptors:

| processo id | file descriptor | file position | ... | leva ao pipe |
| ----------- | --------------- | ------------- | --- | ------------ |
| 1034        | 3               | 0             | ... | 1000         |
| 1035        | 3               | 0             | ... | 1000         |

Ou seja, o file descriptor com número 3 do pai e do filho irão levar ao mesmo
arquivo/pipe/etc.

Isto não quer dizer que todos os file descriptors futuros seram compartilhados!
Por exemplo:

```C
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
  int file_descriptors[2];
  int more_file_descriptors[2];

  pipe(file_descriptors);

  if (fork()) {
    // Parent
    pipe(more_file_descriptors);
    wait(NULL);
  } else {
    // Child
    pipe(more_file_descriptors);
  }

  return 0;
}
```

Ao chamar `pipe()` dentro do pai ou do filho, você está pedindo para o sistema
operacional criar um pipe para aquele processo. O pai e filho receberam pipes
distintos embora possuam o mesmo file descriptor (justamente pois file
descriptors são identificadores únicos do processo).

| processo id | file descriptor | file position | ... | leva ao pipe |
| ----------- | --------------- | ------------- | --- | ------------ |
| 1034        | 3               | 0             | ... | 1000         |
| 1034        | 4               | 0             | ... | 2000         |
| 1034        | 5               | 0             | ... | 2000         |
| 1035        | 3               | 0             | ... | 1000         |
| 1035        | 4               | 0             | ... | 3000         |
| 1035        | 5               | 0             | ... | 3000         |

### Named Pipe (FIFO)

_Ler e escrever no pipe de outro processo_

A diferença deste pipe para o anterior é que qualquer processo pode se ligar a
ele, seja para escrever ou ler, pois ele é praticamente um arquivo no sistema.

O comando utilizado para criar o este pipe é `mkfifo()` e da mesma maneira que
arquivos tem permissões... Você deve passar as permissões do arquivo como
parâmetro, no nosso caso irei passar `0666` (rw-rw-rw).

Lembrando que um pipe só é um pipe se tiver pelo menos um lado de entrada e
outro de saída, ou seja, funções de escrita/leitura do pipe irão ficar travadas
até que o outro lado do pipe exista.

Enquanto não tiver ninguém lendo do pipe, o comando `write()` irá ficar em loop
esperando alguém para ler.  

Enquanto não tiver ninguém escrevendo no pipe, o comando `read()` irá ficar em
loop esperando alguém começar a escrever.  

Vamos aos códigos:  

- Processo 1
	- Tenta criar o named pipe com devidas permissões
	- Abre o named pipe para escrita
	- Escreve no arquivo a mensagem
- Processo 2
	- Tenta criar o named pipe com devidas permissões
	- Abre o named pipe para leitura
	- Lê do arquivo a mensagem

```C
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

int main(void) {
  mkfifo("pipefile", 0666);

  int file_descriptor = open("pipefile", O_WRONLY);
  write(file_descriptor, "hi", 3);
  printf("Message sent\n");
  
  return 0;
}
```

```C
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

int main(void) {
  char message[3];

  mkfifo("pipefile", 0666);

  int file_descriptor = open("pipefile", O_RDONLY);
  read(file_descriptor, &message, 3);
  printf("Message: %s\n", message);
  
  return 0;
}
```

É possível ter mais que um processo lendo do mesmo pipe mas é incerto de quem
receberá o conteúdo ou se dois processos irão receber o mesmo conteúdo.

Também é possível não ficar em loop esperando alguém começar a ler/escrever do
outro lado do pipe, basta fazer um _or_ quando abrindo o pipe
(`O_WRONLY | O_NDELAY` ou `O_RDONLY | O_NDELAY`).

!!!info
	Originalmente chamado de FIFO pelo comportamento clássico
	["first in, first out"](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)),
	porém atualmente é mais conhecido pelo nome _named pipe_ que deixa implicito que
	se comporta basicamente igual a um pipe.
	
	Originalmente criado utilizando a função `mknod()` e passando como argumento
	`S_IFIFO` para especificar o tipo de arquivo. Justamente por está função
	suportar diversos tipos:
	
	| #define  | value   | file type        |
	| -------- | ------- | ---------------- |
	| S_IFSOCK | 0140000 | socket           |
	| S_IFLNK  | 0120000 | symbolic link    |
	| S_IFREG  | 0100000 | regular file     |
	| S_IFBLK  | 0060000 | block device     |
	| S_IFDIR  | 0040000 | directory        |
	| S_IFCHR  | 0020000 | character device |
	| S_IFIFO  | 0010000 | FIFO             |

### Message Queue

_Armazenar dados na fila para outro processo retirar_

A maior diferença deste método para os anteriores é o foco em transferência de
dados estruturados em vez de inteiro/string, o que torna muito importante que o
receptor conheça o formato exato dos dados. O formato dos dados é bem simples:

```c
struct message {
  long message_type;
  struct m {
    // Add as many fields you want here.
  } message;
}
```

O **primeiro campo** da estrutura deve ser um `long` positivo e serve para o
receptor conseguir filtrar pelas mensagens que deseja receber.

O receptor passa para a fila um valor e com isto a fila sabe qual mensagem pegar
para ele:

| Valor |                                                                                          | `if`                     |
| ----- | ---------------------------------------------------------------------------------------- | ------------------------ |
| 0     | Receptor quer a próxima mensagem da fila, não importa qual seja o tipo                   | `true`                   |
| > 0   | Receptor quer a próxima mensagem da fila com aquele tipo                                 | `message_type == X`      |
| < 0   | Receptor quer a próxima mensagem da fila com tipo menor ou igual ao absoluto deste valor | `message_type <= abs(X)` |

!!!danger
	Eu repito, o primeiro campo **deve** ser um número POSITIVO.
	
	Mesmo que o receptor vá utilizar 0, por querer qualquer mensagem, você como
	emissor deve botar um número positivo.
	
	A fila não permite que você bote mensagens com o primeiro campo zero...  

O **segundo campo** da estrutura pode ser qualquer tipo, pois no momento de
inserção na fila você irá informar o tamanho dos dados seguintes ao `long`.

Isto quer dizer que nós poderiamos estruturar de infinitas maneiras nossa
mensagem:

```c
struct message {
  long message_type;
  char data[10];    // 10 bytes
}
```

```c
struct message {
  long message_type;
  int data;         // 4 bytes
}
```

```c
struct message {
  long message_type;
  struct d {
    char name[10];  // 10 bytes
    int age;        // 4 bytes
  } data;           // total: 14 bytes
}
```

Pois podemos calcular o tamanho de qualquer dado/tipo com `sizeof`:

```c
char data[10];

sizeof(data);       // Option 1
sizeof(char) * 10;  // Option 2
```

```c
int data;

sizeof(data);       // Option 1
sizeof(int);        // Option 2
```

```c
struct d {
  char name[10];
  int age;
} data;

sizeof(data);        // Option 1
sizeof(struct d);    // Option 2
```

Se qualquer processo pode se conectar a uma fila, então é preciso evitar que
processos esbarrem em filas de outros processos. Imagina se meu processo insere
algum dado no formato X e outro processo insere na minha fila algum dado no
formato Y... Quem ler dessa fila tera sérios erros.

Para evitar isto, uma fila é identificada por uma chave (do tipo `long`) que é
gerada apartir de duas informações:

- `pathname` que é um caminho para um arquivo que identifica essa aplicação
	- Normalmente o caminho esperado da aplicação: `/home/thiagola92/.local/bin/application`
	- O arquivo precisa existir, caso contrário irá falhar
- `proj_id` que é um inteiro (onde os 8 menores bits são utilizados)
	- Normalmente pessoas botam uma letra qualquer: `'A'` ou `'b'`

As chances de duas aplicações formarem a mesma chave é bem baixo.

Vamos aos códigos:  

- Processo 1
	- Cria a message queue
	- Escreve mensagem na fila
- Processo 2
	- Acessa a message queue
	- Lê mensagem da fila
	- Destroi a fila

```C
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <sys/types.h>

struct message_data {
  int a;
  char b[256];
  float c;
};

struct message {
  long type;
  struct message_data data;
};

int main(void) {
  size_t data_size = sizeof(struct message_data);
  struct message message = {
      1,
      {10, "example", 5.5},
  };

  key_t key = ftok("./send_msg.c", 'A');
  int message_queue_id = msgget(key, 0666 | IPC_CREAT);
  msgsnd(message_queue_id, &message, data_size, 0);
  printf("Message sent\n");

  return 0;
}
```

```C
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <sys/types.h>

struct message_data {
  int a;
  char b[256];
  float c;
};

struct message {
  long type;
  struct message_data data;
};

int main(void) {
  int data_size = sizeof(struct message_data);
  struct message msg;

  key_t key = ftok("./send_msg.c", 'A');
  int msg_queue_id = msgget(key, 0666);
  msgrcv(msg_queue_id, &msg, data_size, 0, 0);

  printf("  a: %d\n  b: %s\n  c: %f", msg.data.a, msg.data.b, msg.data.c);

  // Destroy message queue.
  msgctl(msg_queue_id, IPC_RMID, NULL);

  return 0;
}
```

É importante destruir a fila quando não for mais utiliza-la, pois ela não é
destruida quando o seu processo encerra.

### Shared Memory

_Ler e escrever em um espaço de memória compartilhado entre processos_  

A ideia é pedir ao sistema operacional por um espaço de memória e outros processos também conseguirem pedir para participar deste mesmo espaço de memória.  

Para isto ocorrer, ambos processos precisam de uma maneira de referênciar este espaço de memória. Para resolver isto, é utilizado a mesma maneira do message queue (`ftok()`).  

O comando para pegar um espaço de memória compartilhado é `shmget()` e o início dele é basicamente igual ao message queue:  

```C title="Message Queue"
key_t key = ftok("./send_msg.c", 'A');
int message_queue_id = msgget(key, 0666 | IPC_CREAT);
```

```C title="Shared Memory"
key_t key = ftok("./send_msg.c", 'A');
int shared_memory_id = shmget(key, BUFFER_SIZE, 0666 | IPC_CREAT);
```

Isso ocorre pois ambos foram criados para o [Unix System V](https://en.wikipedia.org/wiki/UNIX_System_V) então não é coincidência a lógica ser parecida.  

Vamos aos códigos:  

- Processo 1
	- Criar memória compartilhada
	- Escrever na memória compartilhada
	- Informa que não está mais utilizando essa memória
- Processo 2
	- Pega o acesso a memória compartilhada
	- Lê a memória compartilhada
	- Informa que não está mais utilizando essa memória
	- Libera o espaço da memória

```C
#include <string.h>
#include <sys/ipc.h>
#include <sys/shm.h>

int MEMORY_SIZE = 256;

int main(void) {
	key_t key = ftok("./send_msg.c", 'A');
	int shared_memory_id = shmget(key, MEMORY_SIZE, 0666 | IPC_CREAT);
	void* shared_memory_address = shmat(shared_memory_id, 0, SHM_W);
	
	strcpy(shared_memory_address, "hello");

	// Inform Kernel that you are no longer using this shared memory.
	shmdt(shared_memory_address);
	
	return 0;
}
```

```C
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/shm.h>

int MEMORY_SIZE = 256;

int main(void) {
	key_t key = ftok("./send_msg.c", 'A');
	int shared_memory_id = shmget(key, MEMORY_SIZE, 0666 | IPC_CREAT);
	void* shared_memory_address = shmat(shared_memory_id, 0, SHM_RDONLY);

	printf("Shared memory text: %s\n", (char*)shared_memory_address);

	// Inform Kernel that you are no longer using this shared memory.
	shmdt(shared_memory_address);

	// Destroy the shared memory.
	shmctl(shared_memory_id, IPC_RMID, NULL);
	
	return 0;
}
```

!!!note
	O sistema operacional não liga para como você irá utilizar aquele espaço, por isto que ele te entrega um ponteiro para void (`void *`).	 

	Não é algo anormal, pois `malloc()` faz o mesmo...  

É importante notar que é igual ao message queue, o espaço de memória não é destruido assim que seu processo encerra.  

> Por que informar que você não está mais utilizado aquele espaço de memória compartilhado?  

Acontece que você não pode destruir enquanto alguém tiver usando... Dito isto, o sistema operacional irá chamar sozinho se seu processo encerrar. Então só é um problema se seu processo executar 24h sem parar e não estiver mais utilizando.  

### Unix Socket

_Comunicação bidirecional entre dois processos_  

!!!note
	[Unix socket](https://en.wikipedia.org/wiki/Unix_domain_socket) é diferente de [Network socket](https://en.wikipedia.org/wiki/Network_socket), um é utilizado localmente e outro para internet.  
	
	API deles é bem parecida então o conhecimento de um ajuda no outro.  

Unix socket é um dos tipos de inodes (arquivo, diretório, link, fifo/named pipe, socket, ...) então note que iremos criar um socket com `socket()` e depois iremos registrar um endereço para referenciar ele com `bind()`.  

É importante entender que endereço/path (`/home/thiagola92/example`) é utilizado pelo kernel para levar a um inode (arquivo, diretório, socket, ...). Quando criamos o socket e recebemos um file descriptor, não temos como compartilhar com outros processos, mas se registrarmos esse file descriptor a um endereço, outros processos poderam achar.  

!!!info
	Quando fizermos esse link, poderemos ver no nosso file system um "arquivo" mas na verdade será um socket (depende de como o seu file system deseja representar sockets mas maioria usa o icone de arquivo).  

Outro detalhe bem importante é que o primeiro socket do server é criado manualmente mas toda vez que alguém se conectar ao seu socket, esta outra pessoa começaram a conexão com um socket único enquanto o outro volta a prestar atenção por novas conexões.  

Vamos aos códigos:  

- Processo 1
	- Cria um socket para usar como server
	- Linkar um endereço ao socket
	- Definir que aceitaremos no máximo 5 requisições
	- Em loop esperando conexões
		- Recebe a mensagem a conexão e devolve a mesma mensagem
- Processo 2
	- Cria um socket para usar como client
	- Encontrar o socket do server graças ao endereço
	- Recebe input do terminal e envia para o server

```C
#include <string.h>
#include <stdlib.h>
#include <stdio.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>

const int BUFFER_SIZE = 256;

struct sockaddr_un local = {
	.sun_family = AF_UNIX,
};

struct sockaddr_un remote = {
	.sun_family = AF_UNIX,
};

int main(void) {
	char *buffer = (char *)malloc(BUFFER_SIZE);
	int file_descriptor = socket(AF_UNIX, SOCK_STREAM, 0);
	
	strcpy(local.sun_path, "/home/thiagola92/Documents/sockets/example");
	unlink(local.sun_path); // remove previous file descriptor if exists.
	
	unsigned int local_length = strlen(local.sun_path) + sizeof(local.sun_family);
	
	bind(file_descriptor, (struct sockaddr *)&local, local_length);
	listen(file_descriptor, 5);

	printf("Listening for connections\n");

	// Forever.
	for (;;) {
		// accept() requires it to be called with the current size of remote.
		unsigned int remote_length = sizeof(remote);
		int file_descriptor2 = accept(file_descriptor, (struct sockaddr *)&remote, &remote_length);

		printf("New connection\n");

		int dead = 0;
		int message_size = 0;

		while(!dead) {
			message_size = recv(file_descriptor2, &buffer, BUFFER_SIZE, 0);

			if (message_size <= 0) {
				dead = 1;
			}

			if (!dead) {
				send(file_descriptor2, buffer, message_size, 0);
			}
		}

		printf("Connection closed\n");
		close(file_descriptor2);
	}
	
	return 0;
}
```

```C
#include <string.h>
#include <stdlib.h>
#include <stdio.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>

const int BUFFER_SIZE = 256;

struct sockaddr_un remote = {
	.sun_family = AF_UNIX,
};

int main(void) {
	char *buffer = (char *)malloc(BUFFER_SIZE);
	int file_descriptor = socket(AF_UNIX, SOCK_STREAM, 0);

	memset(buffer, 0, BUFFER_SIZE);
	printf("Trying to connect...\n");
	strcpy(remote.sun_path, "/home/thiagola92/Documents/sockets/example");
	
	unsigned int remote_length = strlen(remote.sun_path) + sizeof(remote.sun_family);

	connect(file_descriptor, (struct sockaddr *)&remote, remote_length);
	printf("Connected\n");

	for (;;) {
		
		printf("> ");
		fgets(buffer, BUFFER_SIZE, stdin);
		
		if (feof(stdin)) {
			break;
		}
		
		int message_size = 0;
		
		message_size = send(file_descriptor, buffer, strlen(buffer) + 1, 0);

		if (message_size > 0) {
			buffer[BUFFER_SIZE - 1] = '\0';
			printf("echo> %s", buffer);
		} else {
			printf("Server closed connection.\n");
			break;
		}
	}

	close(file_descriptor);
	
	return 0;
}
```

### Network Socket

## High Level
Muitos destes utilizam um dos acima para funcionar.  

### D-Bus

_Servidor cria o ponto de ônibus e cliente pega o ônibus_  

!!!note
	Para estes exemplos você vai precisar instalar os arquivos de desenvolvimento com systemd.  
	
	Em meu Fedora foi:  
	
	```bash
	sudo dnf install systemd-devel
	```

	E compilar com a biblioteca:  
	
	```bash
	clang -o main_read main_read.c -lsystemd
	```

D-Bus é um serviço que fica operando 24hrs em seu computador, servidores se registram justamente para clientes conseguirem enviar mensagens para eles. O maior propósito é IPC entre processos locais, embora de para fazer pela internet, não se recomenda.  

O design é muito focado em modelo orientado a objeto (OOM), então se você já entende um pouco deste modelo, não vai achar estranho os conceitos dentro dele:  

- **Service**: Um serviço é um processo (servidor) responsável por receber mensagens de outros processos (clientes). Este seviço deve se indentificar no D-Bus utilizando [domain name notation](https://en.wikipedia.org/wiki/Domain_name) e este mesmo nome será utilizado para clientes encontra-lo.  
	- Exemplo: `org.freedesktop.impl.portal.desktop.gnome`  
- **Object Path**: Um serviço pode disponibilizar diversos objetos com qual o cliente pode interagir. Este objeto deve se registrar utilizando [path name notation](https://en.wikipedia.org/wiki/Path_(computing)) e este path é utilizado para outros processos interagirem com este tipo de objeto.  
	- Exemplo: `/org/gnome/globalshortcuts`
- **Interface**: Conjunto de métodos, propriedades e sinais que são anexados a um objeto. Sabendo está interface o cliente pode escolher com o que interagir dele. Novamente [domain name notation](https://en.wikipedia.org/wiki/Domain_name) é utilizado para especificar a interface. 
	- Exemplo: `org.gnome.GlobalShortcutsRebind`
- **Property**: Igual a linguagens orientada a objetos, um variável que o cliente pode pegar ou alterar.  
- **Method**: Igual a linguagens orientada a objetos, uma função que o cliente pode chamar e receber o resultado.  
- **Signal**: Pense no [observer pattern](https://en.wikipedia.org/wiki/Observer_pattern) (ou GDScript [`signal`](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)), quando algo ocorre o objeto pode mandar um sinal no D-Bus para avisar todos que estão interessados.  
- **Signature**: É a maneira de descrever o tipo da property/method parameter/method return/... Confira todos os tipos na [documentação](https://dbus.freedesktop.org/doc/dbus-specification.html#type-system).  
	- `Property: b`: propriedade é do tipo boolean
	- `Property: i`: propriedade é do tipo 32-bit integer
	- `Method return: u`: Método retorna um unsigned 32-bit integer
	- `Method parameter: as`: Parâmetro do método é um array de strings
	- `Method parameter: (xx)`: Parâmetro do método é uma struct com dois 64-bit integer

Um comando que ajuda muito a visualizar D-Bus é o `busctl`. Por exemplo, vamos ver alguns dos serviços rodando no meu computador:  

```bash
$ busctl
NAME                            PID   PROCESS         USER    CONNECTION    UNIT                    SESSION   DESCRIPTION
...
org.freedesktop.NetworkManager  940   NetworkManager  root    :1.14         NetworkManager.service  -         -
org.freedesktop.timesync1       -     -               -       (activatable) -                       -         -
org.gnome.DisplayManager        1000  gdm             root    :1.22         gdm.service             -         -
...
```

Vamos dizer que estamos interessado em saber os objetos do `org.gnome.DisplayManager`:  

```bash
$ busctl tree org.gnome.DisplayManager
└─ /org
  └─ /org/gnome
    └─ /org/gnome/DisplayManager
      ├─ /org/gnome/DisplayManager/Displays
      │ └─ /org/gnome/DisplayManager/Displays/2
      ├─ /org/gnome/DisplayManager/LocalDisplayFactory
      ├─ /org/gnome/DisplayManager/Manager
      └─ /org/gnome/DisplayManager/RemoteDisplayFactory
```

Vamos dar uma olhada no que o objeto `/org/gnome/DisplayManager/Displays` oferece:  

```bash
$ busctl introspect org.gnome.DisplayManager /org/gnome/DisplayManager/Displays
NAME                                TYPE      SIGNATURE  RESULT/VALUE  FLAGS
org.freedesktop.DBus.Introspectable interface -          -             -    
.Introspect                         method    -          s             -    
org.freedesktop.DBus.ObjectManager  interface -          -             -    
.GetManagedObjects                  method    -          a{oa{sa{sv}}} -    
.InterfacesAdded                    signal    oa{sa{sv}} -             -    
.InterfacesRemoved                  signal    oas        -             -    
org.freedesktop.DBus.Peer           interface -          -             -    
.GetMachineId                       method    -          s             -    
.Ping                               method    -          -             -    
org.freedesktop.DBus.Properties     interface -          -             -    
.Get                                method    ss         v             -    
.GetAll                             method    s          a{sv}         -    
.Set                                method    ssv        -             -    
.PropertiesChanged                  signal    sa{sv}as   -             -    
```

Lembra quando eu falei que uma interface era um conjunto de métodos, propriedades e sinais que são anexados a um objeto? Você notou que eu **nunca** falei que um objeto só podia ter uma interface? Ter uma interface apenas quer dizer que seu objeto implementa tudo que aquela interface espera que o objeto tenha. Se você já programou em Rust, deve achar isto bem parecido com `traits`.  

Vamos aos códigos:  

- Processo 1
	- Prepara a virtual table que será utilizada
	- Conecta ao bus
	- Link a virtual table ao objeto de um bus
	- Reserva o nome de serviço
	- Loop
		- Processa uma requisição
		- Se não tiver requisições no momento, entra em espera
- Processo 2
	- Conecta ao bus
	- Chama método do objeto de um serviço que está no bus
	- Processa o retorno

!!!warning
	Lembresse que eu estou tirando a parte de verificar erro... Mas é bem importante você pegar o resultado das funções para saber se deu erro.  

```C
#include <systemd/sd-bus-protocol.h>
#include <systemd/sd-bus-vtable.h>
#include <systemd/sd-bus.h>

const char* SERVICE_NAME = "com.thiagola92";
const char* OBJECT_PATH = "/Manager";
const char* INTERFACE_NAME = "Manager.Listener";

int echo(sd_bus_message* message, void* userdata, sd_bus_error* error) {
	char* string;
	
	sd_bus_message_read(message, "s", &string);
	
	return sd_bus_reply_method_return(message, "s", string);
}

static const sd_bus_vtable virtual_table[] = {
	SD_BUS_VTABLE_START(0),
	SD_BUS_METHOD("Echo", "s", "s", echo, SD_BUS_VTABLE_UNPRIVILEGED),
	SD_BUS_VTABLE_END,
};

int main(void) {
	sd_bus_slot* slot = NULL;
	sd_bus* bus = NULL;
	
	sd_bus_open_user(&bus);
	sd_bus_add_object_vtable(bus, &slot, OBJECT_PATH, INTERFACE_NAME, virtual_table, NULL);
	sd_bus_request_name(bus, SERVICE_NAME, 0);

	for (;;) {
		int result = sd_bus_process(bus, NULL);

		// No operation are pending, so we wait I/O event.
		if (result == 0) {
			sd_bus_wait(bus, -1);
		}
	}

	sd_bus_slot_unref(slot);
	sd_bus_unref(bus);

	return 0;
}
```

!!!note
	A função `sd_bus_open()` pode acabar conectando bus de sistema, então para termos certeza de estar utilizando bus de usuário vamos utilizar `sd_bus_open_user()` (existe `sd_bus_open_system()` caso queira só o de sistema).  

```C
#include <stdlib.h>
#include <string.h>
#include <systemd/sd-bus.h>

const char* SERVICE_NAME = "com.thiagola92";
const char* OBJECT_PATH = "/Manager";
const char* INTERFACE_NAME = "Manager.Listener";

int main(void) {
	sd_bus* bus = NULL;
	int result = sd_bus_open_user(&bus);
	sd_bus_error error = SD_BUS_ERROR_NULL;
	sd_bus_message* message = NULL;
	
	sd_bus_call_method(
		bus,
		SERVICE_NAME,
		OBJECT_PATH,
		INTERFACE_NAME,
		"Echo",
		&error,
		&message,
		"s",
		"Hello world"
	);

	const char* response;
	
	sd_bus_message_read(message, "s", &response);
	printf("Response: %s\n", response);
	
	sd_bus_error_free(&error);
	sd_bus_message_unref(message);
	sd_bus_unref(bus);

	return result < 0 ? EXIT_FAILURE : EXIT_SUCCESS;
}
```

### HTTP

### RPC

### WebSocket

## References

- https://beej.us/guide/bgipc/
- https://en.wikipedia.org/wiki/Inter-process_communication
- https://www.youtube.com/watch?v=Y2mDwW2pMv4
- https://www.youtube.com/watch?v=83M5-NPDeWs
- https://man7.org/linux/man-pages/man2/sigaction.2.html
- https://man7.org/linux/man-pages/man3/sigqueue.3.html
- https://en.wikipedia.org/wiki/Signal_(IPC)
- https://en.wikipedia.org/wiki/Pipeline_(Unix)
- https://en.wikipedia.org/wiki/File_descriptor
- https://man7.org/linux/man-pages/man3/mkfifo.3.html
- https://man7.org/linux/man-pages/man2/mknod.2.html
- https://man7.org/linux/man-pages/man7/inode.7.html
- https://0pointer.net/blog/the-new-sd-bus-api-of-systemd.html
- https://man7.org/linux/man-pages/man3/sd-bus.3.html
- https://man7.org/linux/man-pages/man2/socket.2.html
- https://man7.org/linux/man-pages/man2/bind.2.html
- https://man7.org/linux/man-pages/man2/accept.2.html
- https://man7.org/linux/man-pages/man3/sd_bus_open.3.html
- https://man7.org/linux/man-pages/man3/sd_bus_open_user.3.html
