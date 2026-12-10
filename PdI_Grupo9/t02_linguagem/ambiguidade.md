**Anexo A.1**
1. «O bibliotecário viu o aluno com o portátil.»
2. «Todos os utilizadores requisitaram um livro.»
3. «A obra está em reparação.»
4. «O Pedro disse ao Rui que ele tinha uma multa.»
5. «Que maravilha, o catálogo está outra vez em baixo!»
6. «Procuro relatórios e teses de 2025.»
7. «Encontrei o título no catálogo.»
8. «Pode deixar a mochila à entrada?»



1-> Sintática

2-> Semântica

3-> Lexical Polissemia

4-> Semântica

5-> Pragmática

6-> Sintática

7-> Semântica

8-> Pragmática



1-> O bibliotecário, que tinha o portátil consigo, viu o aluno.
-> O bibliotecário viu o aluno que trazia um portátil. 



2-> Todos os utilizadores requisitaram livros diferentes.
-> Todos os utilizadores requisitaram o mesmo livro.



3-> O edifício está em obras de reparação.
-> A obra do prédio está em reparação.


4-> O Pedro disse ao Rui que o Pedro tinha uma multa.
-> O Pedro disse ao Rui que o Rui tinha uma multa.


5-> Infelizmente, o catálogo está outra vez em baixo.
-> Ainda bem que o catálogo está outra vez em baixo.



6-> Procuro relatórios de 2025 e teses de 2025.
-> Procuro relatórios de qualquer ano e teses de 2025. 


7-> Encontrei o nome do livro no catálogo.
-> Encontrei o livro no catálogo.


8-> Tem permissão para deixar a mochila à entrada?
-> Por favor, deixe a mochila à entrada.


**Frases originais:**

1.Sintática: O técnico analisou os servidores e base de dados comprometidas da biblioteca.
-> O técnico analisou servidores intactos e bases de dados que foram comprometidas da biblioteca.
-> O técnico analisou os servidores comprometidos e as bases de dados intactas da biblioteca.
-> O técnico analisou os servidores e as bases de dados da biblioteca, que estão ambas comprometidas.

2.Lexical: Há um problema na rede.
-> Há um problema na rede de pesca.
-> Há um problema na rede da internet.

3.Semântica: O analista disse ao administrador que ele tinha um vírus no portátil.
-> O analista disse ao administrador que o analista tinha um vírus no portátil.
-> O analista disse ao administrador que o administrador tinha um vírus no portátil.

4.Pragmática: Que divertido, o endereço IP da biblioteca está vulnerável!
-> É preocupante que o endereço IP da biblioteca está vulnerável.
-> É entusiasmante saber que o endereço IP da biblioteca está vulnerável.

**Anexo A.2**
1. R1 — «Os estudantes podem requisitar até 5 livros durante 15 dias.»
2. R2 — «Os docentes têm prazos maiores e não pagam multas, exceto nas obras de reserva.»
3. R3 — «É aplicada uma multa de 0,50 € por dia a partir do terceiro dia de atraso.»
4. R4 — «As obras raras só podem ser consultadas na sala de leitura por utilizadores
autorizados.»

R1—> Semântica
**Decisões tomadas:**
-> O limite de **5 exemplares** aplica-se a **empréstimos ativos em simultâneo**, dispondo cada exemplar de um prazo individual de **15 dias**.
-> A contagem é feita por **exemplar físico** (dois exemplares do mesmo título contam como 2 empréstimos).
-> A requisição só é autorizada se o estudante não tiver exemplares em atraso nem multas por liquidar.

**Pseudocódigo:**
SE perfil == "estudante" ENTÃO
    SE tem_atrasos == FALSO E multa_pendente == 0.00 ENTÃO
        SE emprestimos_ativos < 5 ENTÃO
            AUTORIZAR empréstimo de 1 exemplar
            DEFINIR prazo_devolucao = data_atual + 15 dias
            INCREMENTAR emprestimos_ativos em 1
        SENÃO
            BLOQUEAR requisição ("Limite máximo de 5 exemplares em simultâneo atingido")
        FIM SE
    SENÃO
        BLOQUEAR requisição ("Regularize atrasos ou multas pendentes antes de requisitar")
    FIM SE
SENÃO
    APLICAR regra correspondente ao perfil do utilizador
FIM SE

---

R2-> Semântica

**Decisões tomadas:**
-> Para obras gerais, o docente tem prazo de 30 dias (até 10 exemplares) e isenção de multa.
-> Nas obras de reserva, perde ambos os benefícios: prazo de 3 dias e multa normal (0,50 €/dia a partir do 3.º dia de atraso).

**Pseudocódigo:**
SE perfil_utilizador == "docente" ENTÃO
    SE categoria_obra == "reserva" ENTÃO
        DEFINIR prazo_emprestimo = 3 dias
        DEFINIR isencao_multa = FALSO
        APLICAR regime_multa_padrao (0.50 €/dia a partir do 3.º dia de atraso)
    SENÃO // Obras gerais
        SE emprestimos_ativos < 10 ENTÃO
            DEFINIR prazo_emprestimo = 30 dias
            DEFINIR isencao_multa = VERDADEIRO
            AUTORIZAR empréstimo
        SENÃO
            BLOQUEAR requisição ("Limite máximo de 10 exemplares em simultâneo atingido")
        FIM SE
    FIM SE
SENÃO
    APLICAR regra específica do perfil do utilizador
FIM SE

---

R3-> Semântica

**Decisões tomadas:**
-> Tolerância gratuita nos primeiros 2 dias; multa ativa a partir do 3.º dia inclusive (dias_atraso >= 3).
-> Cálculo apenas sobre os dias penalizáveis (dias_atraso - 2), em dias seguidos e por cada exemplar em atraso.

**Pseudocódigo:**
SE isencao_multa == VERDADEIRO OU dias_atraso < 3 ENTÃO
    multa_exemplar = 0.00
SENÃO // dias_atraso >= 3 E isencao_multa == FALSO
    dias_penalizaveis = dias_atraso - 2
    multa_exemplar = dias_penalizaveis * 0.50
    REGISTAR multa_exemplar na conta do utilizador
    BLOQUEAR novas requisições até devolução E pagamento
FIM SE

---

R4-> Sintática e Semântica

**Decisões tomadas:**
-> Proibição de empréstimo domiciliário para obras raras.
-> Consulta exclusiva na sala de leitura, limitada a 1 obra rara de cada vez, apenas para utilizadores com autorização validada (docentes e investigadores por omissão; restantes perfis mediante aprovação prévia).

**Pseudocódigo:**
SE categoria_obra == "rara" ENTÃO
    PROIBIR empréstimo domiciliário
    SE local_pedido == "sala_leitura" E autorizacao_obras_raras == VERDADEIRO ENTÃO
        SE obras_raras_em_consulta == 0 ENTÃO
            AUTORIZAR consulta presencial supervisada na sala de leitura
        SENÃO
            NEGAR pedido ("Apenas é permitida a consulta de 1 obra rara de cada vez")
        FIM SE
    SENÃO
        NEGAR acesso ("Consulta restrita à sala de leitura e a utilizadores autorizados")
    FIM SE
SENÃO
    APLICAR regras normais de consulta ou empréstimo
FIM SE

---

&#x20;

