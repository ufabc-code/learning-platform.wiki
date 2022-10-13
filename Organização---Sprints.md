### **SPRINT 1: Administração**
<br> área de perfil admin para inclusão de aulas com necessidade de incluir código de resposta na linguagem desejada;
- Criação de cursos (link lateral)
	- CRUD aulas
		- Front ([tela admin - edit modulo](https://drive.google.com/file/d/1e4-5FGrgJKWt7l1VpgdGR_MvzHiq5OVD/view?usp=sharing))
		- Back (Robert - só mockar)



(Tudo menos MongoDB)


### **SPRINT 2: Aulas**
<br> criação de 3 aulas (grupo grub) e visualização do aluno + inicio do algoritmo de anki (ordenação por tempo → última vez que a pessoa acessou a aula)
- Visualização do aluno
	- Front (lista de lições → ux de progresso do aluno na lição X)
	- Back (endpoint de validações de cada tarefa → se a resposta 			está certa; conclusão do conjunto de lições; algoritmo anki)

### **SPRINT 3: Perfil + Testes algoritmo**
<br> perfil usuário com histórico de estudos + finalização do algoritmo de anki (peso de erro, quantidade de repetições);
- Criação de perfil (link lateral)
	- CRUD perfil
	- Front ()
	- Back ()

### **SPRINT 4: BD + Login**
<br> integração bd + autenticação via google + configuração do ci/cd;

**Como vai funcionar as aulas? **
•	Perguntas de escrever código (prática do conhecimento)
o	Exibir código de resposta para cada linguagem cadastrada na aula;
•	Verdadeiro e falso + 0 Múltipla escolha (reforço da teoria)
o	Exibir resposta correta e explicação da alternativa correta;

**Notas:**
1.	nas questões de prática de código, será disponibilizado um template básico nas perguntas de código para cada linguagem, com o objetivo de avaliar o conhecimento acerca da lição especificamente e não de estrutura do código.
2.	Todos os códigos serão avaliados através de testes com saídas esperadas;




Tecnologias
	Front-end: React.js, Next.js, Taiwind CSS,  
Back-end: Next.js, 
Banco de dados: MongoDB
Testes: Jest, Testing library
