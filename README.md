# simulado-arquiteturajavacomspringboot

Aluno: Caio Ruan Oliveira Nascimento

Respostas: 
1) POO é o jeito de pensar o código com objetos. Facilita manter e reaproveitar.

2) Encapsulamento protege os dados, só mexe no que precisa.

3) Os atributos estão públicos, qualquer um mexe. Melhor deixar privado para não virar bagunça.

4) Porque eles controlam os dados.

5) Private double preco; / assim não tem como mexer diretamente no valor.

6) É uma ferramenta que facilita a criação em Java, a vantagem é que já vem tudo "mastigado", as configurações já feitas, ou seja, mais ágil e bem mais prático.

7) @RestController

8) Mostra o “caminho” da classe ou método.

9) Tá bagunçado, controller vai direto pro banco.

10) GET: Buscar / POST: Criar / PUT: Atualizar / DELETE: Apagar.

11) JPA conecta Java ao banco, Hibernate faz na prática, sem SQL manual.

12) @Entity.

13) @Id identifica / @GeneratedValue cria sozinho.

14) Guardar e mudar os produtos / Buscar e apagar produtos no banco.

15) JPA poupa trabalho e deixa rápido.

16) DTO é só pacote de dados, evita bagunça e expor info.

17) Porque está expondo a entidade direto na API, Pode vazar dados, o ideal seria usar DTO.

18) Service é onde a lógica rola, decide o que pode antes de mexer nos dados.

19) Regra de negócio fica na service, controller só chama.

20) Porque senão vira bagunça, isso é função do service.
  
21) SRP: cada classe faz uma coisa só.

22) Aqui viola SRP, controller tá fazendo 3 coisas ao mesmo tempo.

23) OCP: não mexe no que já funciona, só adiciona.

24) LSP: extensão tem que funcionar sem quebrar nada.

25) ISP: interfaces pequenas, cada classe usa só o que precisa.

26) Aqui viola ISP, força a implementar coisas desnecessárias.

27) DIP: depende de interface, não de classe.

28) Prática DIP: passar a interface pronta, não criar classe dentro do código.
  
29) Fluxo: cliente manda → controller recebe → service roda lógica → repository mexe no banco → volta tudo pro controller → cliente recebe.

30) Deixando cada coisa no seu quadrado, é muito mais fácil organizar e fazer a manutenção. 




