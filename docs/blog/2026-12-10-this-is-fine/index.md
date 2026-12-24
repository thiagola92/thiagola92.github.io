# This is Fine
!["this is fine" face when everything is on fire](this_is_fine.png)  
[_"This is fine"_](https://www.youtube.com/watch?v=0oBx7Jg4m-o) é minha reação ao ver diversos problemas aparecendo.  

O estilo deste post vai ser um pouco diferente, eu vou jogar diversos problemas da sociedade atual e eu gostaria que você refletisse como você solucionaria.  

!!!tip
	Não existe resposta certa... Ao menos que você seja advogado, neste caso você provavelmente sabe o que é certo e errado no seu país.

	Enfim, A brincadeira é cada um tentar imaginar como solucionaria o problema, pense nisto como um exercício mental.  

	!!!note
		Eu vou esconder minha resposta para não influenciar sua resposta (clique na pergunta para ver ela).  

## Privacidade
Hoje em dia todo mundo tem uma câmera e a qualquer momento podem sacar o celular e começar a gravar.  

???question "Onde você limitaria pessoas de gravarem os outros?"  
	A princípio em público é válido para mim.  
	Mas eu teria que refletir sobre o caso de paparazzi e stalker...  

Hoje em dia muitos lugares tem adotado câmeras inteligentes gravando a rua ([Flock](https://en.wikipedia.org/wiki/Flock_Safety), [Gabriel](https://pt.wikipedia.org/wiki/Gabriel_(empresa))).  

???question "Tudo bem uma empresa privada gravar onde você esteve na rua?"  
	Eu acho muito bom ter câmeras na rua para gravarem crimes.  
	
	Mas eu sou pessimista então se você me falar que isto está sendo armazenado na núvem... Eu vou assumir que cedo ou tarde vai ser hackeado ou alguém corrupto vai olhar 🫤.  

	Armazenar nas próprias câmeras seria aceitável para mim, pois agora hackers/corruptos teriam que manualmente ir nas câmeras para conseguir as gravações (o que levanta o nível de segurança para mim).  

???question "Tudo bem se for o governo gravando?"  
	Para mim é [trocar seis por meia dúzia](https://pt.wiktionary.org/wiki/trocar_seis_por_meia_d%C3%BAzia)... Repito a resposta acima 😂.  

???question "Por quanto tempo se pode armazenar este tipo de informação?"  
	Não tenho resposta para isto.  

Hoje em dia tem ficado mais fácil esconder quando se está gravando, por causa de acessórios que se usa naturalmente no corpo ([smartwatch](https://en.wikipedia.org/wiki/Smartwatch) e [smartglasses](https://en.wikipedia.org/wiki/Smartglasses)).  

???question "Como previnir que pervertidos abusem dessa tecnologia?"
	Obviamente punir quem utilizar de forma indecente. O difícil é previnir danos...  
	
	A pessoa tira foto por baixo de alguém que está de saia e públicou na internet. Mesmo que a gente puna o pervertido, o dano já foi causado.  

	Ouvi dizer que é obrigado a ter luz nos smartglasses mas parece algo fácil de burlar.  

Mais e mais objetos incluem interação por voz (Alexa da amazon, smart TVs, ...).  

???question "Tudo bem usarem essas gravações para melhorarem os serviços deles?"
	Minha opnião é que não.  

	Você já pagou pelo produto e qualquer melhoria não deveria vir a custo de suas informações.  
	Sem contar que quanto mais empresas pedirem isso, mais pontos para essa informação ser roubada.  

???question "Entrar na casa de alguém que concordou com os termos de uso deles, automaticamente aplica pra você?"
	Acho meio absurdo que você pode estar visitando um amigo, ser gravado e seus dados serem passados para a empresa do aparelho sem você nem saber.  

É bem normal hoje em dia ver termos de uso atualizando e pedindo para você concordar com os novos termos. Esses termos costumão ser longos e chatos de ler.  

???question "Tudo bem termos serem atualizados?"
	Sim pois erros ocorrem... Porém a maneira como eles são atualizados não é nada transparente.  
	Em programação nós temos ferramentas que nos dizem exatamente o que mudou no texto e é algo que poderia ser implementado nos termos de uso.  

	![Example of using Git](./git_diff.png)  

	Em vermelho é como estava a linha e em verde é como a linha ficou depois da mudança.   

	Além disso acho que termos jamais deveriam ser apresentados de maneira que não de para copiar e colar o texto. Pois isso dificulta a leitura dos termos quando realmente necessário.  

Empresas nascem e empresas morrem. Mas a novidade é empresas pegarem os dados das que morreram para utilizar dentro de si (por exemplo, para treinar IA).  

???question "O que deve acontecer com os seus dados de uma empresa depois que ela morre?"
	Na minha opnião, deveriam ser destruidos.  
	Isto forçaria as empresas a comprarem as outras antes que elas morressem se quisessem os dados dela.  

## Open Source
Com o avanço da internet, mais e mais pessoas decidiram compartilhar seus códigos com os outros.  

Estes códigos podem vir com diversas licenças.  

???question "Licenças inclusas em código jogados na internet são coisas sérias ou são besteiras?"
	Ao meu ponto de vista deveriam ser tratadas como coisas sérias.  
	Só porque o código está a vista, não quer dizer que você pode pegar e fazer o que quiser com ele.  
	
	Na vida real se tiver um papel escrito "não tire foto" em um item do museu, então você não deveria tirar foto.  

Com o avanaço da IA, mais e mais pessoas decidiram coletar estes códigos para treinar seus modelos.  

???question "Coletar estes dados quer dizer que você concordar com a licensa que está neles?"
	Sim. Ignorar a licença não deveria te dar o direito de utilizar o código como quiser.

	Observação: Coletar/Leitura/Parsing são tudo equivalentes para mim, qualquer análise sobre o código que não seja para a pura visualização de um usuário, conta como "coletar".  

Em um ataque DDoS, muitas requisições são enviadas a um server até que ele saia do ar ou não consiga atender outros clientes.  

???question "Web scrapping em alta demanda, deveria ser púnido como um ataque DDoS?"
	Sim, embora a intenção do web scrapping seja coletar dados e não de derrubar o servidor, ainda pode causar grandes danos ao servidor e pessoas deveriam ser responsabilizar por isto.  

	Lembrete: Cada requisição custa dinheiro para o servidor (cada página, cada imagem, cada hotlink, ...).  

???question "Qual a linha entre que torna web scrappinge um ataque?"
	Não sei... Eu gosto da habilidade de fazer um scrapper quando necessário para obter alguma informação. Mas eu sei que se uma linha não for desenhada, pessoas vão abusar.  

	É importante entender que eu não estou discutindo como descobrir se um acesso foi um crawler ou não, pois sei que é algo difícil de saber. Mas apenas quero definir certo e errado pois caso algum dia uma investigação a uma empresa ocorra, nós teriamos mais uma coisa para adicionar a lista 😁.  

Auditar uma empresa é algo que da trabalho e que pode raramente ocorrer em caso de empresas privadas, porém sabemos que empresas precisam ter uma organização mínima com certos dados se não tomam multas.  

???question "Os dados de aprendizagem devem ser inclusos nos dados auditáveis?"
	Sim, armazenar o modelo gerado também.  

	Uma coisa muito importante é conseguir provar que aqueles dados foram utilizados para gerar aquele determinado modelo. Se importante de reproduzir uma resposta de um modelo de IA. Não importa se isso gera o trabalho de armazenar diversas variáveis ou valores random usados.  

## Workers Right
Motoristas de Uber e entregadores de Ifood são considerados profissionais autônomos e por isto **não** ganham muitos direitos como os trabalhadores CLT.  

???question "Trabalhar 8 horas por dia como profissional autônomo deveria te dar direitos próximos ao de CLT?"
	Sim? É um assunto complexo e é difícil de categorizar este tipo de trabalhador.  

	Mas uma coisa que todo mundo deve ser é que esse modelo é usadoo por empresas para diminuir o custo com mão de obra. Parece uma tática justamente para evitar dar muitos direitos aos funcionários e evitar responsabilidade das ações dos funcionários.  

## Blind Trust
É muito normal criar produtos e vende-los em um marketplace, em vez de diretamente para um cliente. Isto quer dizer que o marketplace tem acesso a quantas pessoas visitaram, quantas vendas foram feitas, quanto tempo olharam o produto...  

Este tipo de informação pode ser usada de diversas maneiras. Por exemplo, apresentar em primeiro da busca os mais vendidos.  

???question "Marketplaces podem estudar seu produto para fim de apresentação?"
	Sim, pois ajuda cliente a achar um produto de confiança e qualidade.  

???question "Marketplaces podem estudar seu produto para fim de produzir produtos?"
	Essa pergunta está muito relacionada ao que Amazon fez no passado. Saber os produtos mais vendidos para criar produtos próprios e botar na frente das buscas.  

	Eu diria que não pois é muito perigoso permitir. Se você deseja lançar um produto próprio, eu prefiro que você lance separando em uma segunda empresa dedicada ao produto e o tratamento com o marketplace seja o mesmo que outros produtos.  

Para bem ou mal, IA tem crescido e feito parte da produção de serviços e produtos.  

???question "Plataformas de IA podem estudar o produto desenvolvido com a tecnologia delas?"
	Na minha opnião não. Se tudo que você fizer utilizando IA, da permissão para eles copiarem, então você não tem motivo para produzir algo novo.  

	Ainda por cima, eles sempre teram a vantagem de poderem gastar mais tokens que você pois é o seu dinheiro que vai estar pagando o token deles.  

???question "Plataformas de IA podem produzir produtos iguais aos que elas ajudaram a produzir?"
	Sim... Mas respeitando a privacidade dos usuários delas. Não pode ser usado os dados de usuário para isto e seria bom se fosse uma empresa separada novamente.  

Com a globalização (graças a internet), ideais tem se espalhado em uma velocidade inacreditável. Em um ou dois anos podemos ver ideias crescerem e descerem (também chamado de hype).  

???question "Que ideias/tecnologias você consegue pensar que subiram e desceram?"
	- Blockchain
	- Criptomoeda
	- NFT
	- Metaverso
	- Self-driving cars
	- Low-code
	- No-code
	- Bets

## Let Others Clean the Mess
- advantages of being first to do... destroy your trees and tell others not to (push environment care to others)
- create a lot of polution and push others to solve the problem

## Capitalism Bug
- copyright precisa ser atualizado para não desmotivar as pessoas a inovarem (se é legal copiar por que fazer software local?)
- reverse engineer and competitive games (valorant anticheat)
- Existe uma industria de bloquear propaganda, isso parece apenas mostrar o quão propagandas estão saindo do controle
- Falta de concorrência, pois a melhor tática é coletar dados dos outros e tentar fazer algo com isto (justamente pq custa muito para uma concorrência nascer)
- Barreira de entrada em computação aumentou para ser "quem tiver verba maior" (não existe mais o sonho de estudar e conseguir emprego bom se IA continuar sendo uma dependência grande)

## Responsability
- Service vs Tool (big techs don't take responsibility for generating wrong content because call it a tool and make user responsible)
- deepfake probably is a crime and shouldn't take long to know

## Owning Nothing
- sharing data with third party instead of creating or buying to integrate the technology (people stop selling tools and now selling services)
- IA causou a compra de muito hardwares mas antes disso bitcoin também tinha causado a compra de muito hardware
- Se grande parte do que você "compra" é alugar, então você não possui aquilo. Em que tipo de mercado podemos ver isto sendo um problema?
	- Steam: dificilmente pessoas vão querer sair da steam dado q sua coleção de jogos estão lá
	- Amazon books: // // // livros estão lá
	- Se esses mercados focarem em crianças, desde criança pessoas se sentiram presas a essas plataformas
- AI naturally causing vendor lock-in, because it generates documentation with a lot of text which causes to be dificult for humam to read... how reading looking for details is hard in a long text wall, people will use AI to look for the answer

## Learning Problem
- if AI can't automate 100% perfectly than a human needs to finish but if the human doesn't practice manual task, how it will be able to finish what the AI couldn't?
- using AI to prepare a documentation is dangerous but okay i guess...
- people using AI to summarize documentation is weird... using it feel like you are saying that the text was badly wroted For example:
	- hey Bob, send to my email everything that you did today.
	- okay boss (write the text and send)
	- hey AI, summary what Bob did as bullet points
- Couldn't the Boss just ask for bullet points?

## Revolution
- revolução industrial foi ótima por introduzir novas tecnologias, revolução industrial foi péssima por causar muito desemprego e diminuir qualidade de vida
- nós estamos vivendo a automação de conhecimento, não estamos apenas fazendo máquinas fazerem X ou Y. agora nós coletamos conhecimentos gerais e estamos juntando com a habilidade de fazer X ou Y, o que causa muito desemprego

## Dangerous
- with the quantity of machines and power are being spend in data centers, would be enough to crack a password hash?

## Abuse
- Compare youtube still playing when locking desktop vs android

## Power
- irónico empresas de IA adicionarem maneiras de identificar os textos gerados pela IA deles mas nós n temos como conferir se o texto deles foi gerado por conteúdo nosso
- only they can have access to "hack power"

## References
- https://www.youtube.com/watch?v=9iCtq4NJ7o8
- https://coveryourtracks.eff.org/
- https://youtu.be/Lt0065jujLs?t=1244
