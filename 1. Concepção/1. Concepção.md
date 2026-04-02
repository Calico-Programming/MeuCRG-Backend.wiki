Esta seção define o porquê do sistema existir e qual problema ele resolve. É o ponto de partida para o desenvolvimento do sistema, deixando bem claro: 

- Qual é a dor do usuário
- Qual é a proposta do sistema
- Qual é o diferencial

## 1.1. Contexto

O sistema foi concebido com o objetivo principal de permitir que estudantes visualizem como suas notas, tanto em disciplinas atuais quanto em disciplinas futuras, impactam diretamente no seu Coeficiente de Rendimento Geral (CRG).

Nos sistemas acadêmicos tradicionais, esse tipo de análise não é facilmente acessível, exigindo cálculos manuais ou interpretações pouco intuitivas. Isso dificulta o planejamento acadêmico e a tomada de decisões por parte dos alunos.

A partir dessa necessidade, o projeto foi estruturado com foco central na anonimidade do usuário. Para isso, foi definida a utilização da matrícula convertida em hash como forma de identificação, permitindo o registro de dados sem expor informações pessoais e evitando a duplicidade de usuários.

Com o armazenamento de dados relevantes para o meio acadêmico, surgiu a ideia de gerar análises agregadas sobre o desempenho acadêmico, como distribuições de notas e padrões por disciplina. Essas informações são apresentadas de forma coletiva, sem qualquer exposição de dados individuais, reforçando o compromisso do sistema com a privacidade.

O compartilhamento de dados para fins de análise coletiva é totalmente opcional, garantindo que o usuário mantenha controle sobre suas informações. O uso da matrícula (em formato de hash) não é obrigatório para utilização do sistema, porém é necessário para habilitar o compartilhamento de dados, assegurando a integridade e consistência das informações coletadas.

A segurança e o anonimato dos usuários são o princípio fundamental do projeto, guiando todas as decisões relacionadas à coleta, armazenamento e exibição de dados.

## 1.2. Problema

Estudantes do ensino superior não possuem ferramentas adequadas para analisar de forma prática e precisa o impacto de suas notas no Coeficiente de Rendimento Geral (CRG), especialmente ao considerar cenários futuros, como disciplinas ainda não cursadas.

Os sistemas acadêmicos institucionais, em geral, limitam-se à exibição de informações estáticas, como histórico e notas já consolidadas, não oferecendo recursos que auxiliem no planejamento acadêmico ou na simulação de desempenho.

Além disso, não há acesso facilitado a dados agregados sobre o desempenho coletivo dos alunos, como médias por disciplina, distribuição de notas ou tendências de aprovação e reprovação. Quando esses dados existem, normalmente não são acessíveis aos estudantes ou não são apresentados de forma clara e útil.

Outro problema relevante está relacionado à privacidade: soluções que poderiam coletar e analisar dados acadêmicos em larga escala frequentemente não garantem anonimato adequado, o que desencoraja o compartilhamento de informações e compromete a confiabilidade dos dados.

Dessa forma, há uma lacuna entre a necessidade dos estudantes por ferramentas de análise e planejamento acadêmico e as soluções atualmente disponíveis, especialmente quando considerados aspectos como simulação de CRG, acesso a dados coletivos e garantia de anonimato.

## 1.3. Objetivo do Sistema

O sistema MeuCRG tem como objetivo fornecer aos estudantes uma ferramenta que permita acompanhar e analisar o impacto de suas notas no Coeficiente de Rendimento Geral (CRG), incluindo a possibilidade de simular cenários com disciplinas atuais e futuras, auxiliando no planejamento acadêmico.

Além disso, o sistema busca oferecer uma visão mais ampla do desempenho acadêmico por meio da disponibilização de dados agregados, como médias e distribuições de notas por disciplina, permitindo que os usuários compreendam melhor o contexto geral de seus cursos.

O MeuCRG também tem como objetivo garantir a privacidade dos usuários, adotando mecanismos que asseguram o anonimato dos dados, como a utilização de identificadores em formato de hash e a definição de que o compartilhamento de informações é opcional e controlado pelo próprio usuário.

Dessa forma, o sistema integra análise individual, suporte à tomada de decisão acadêmica e geração de conhecimento coletivo, mantendo como princípio fundamental a segurança e a não exposição de dados pessoais.

## 1.4. Proposta da Solução

A solução proposta pelo MeuCRG consiste no desenvolvimento de uma plataforma que permita ao usuário registrar suas disciplinas e notas de forma simples, possibilitando o cálculo automático do Coeficiente de Rendimento Geral (CRG) e a simulação de diferentes cenários acadêmicos.

O sistema permitirá que o estudante adicione tanto disciplinas já cursadas quanto disciplinas futuras, informando notas reais ou estimadas, de modo a visualizar como diferentes desempenhos impactam diretamente no seu CRG. Dessa forma, o usuário poderá utilizar a plataforma como ferramenta de planejamento acadêmico.

Para garantir a privacidade, a solução adota um modelo de anonimização baseado na utilização de identificadores em formato de hash, evitando o armazenamento de dados pessoais sensíveis. O compartilhamento de dados será opcional, sendo realizado apenas mediante consentimento do usuário.

Os dados compartilhados serão utilizados exclusivamente para a geração de informações agregadas, como médias, distribuições de notas e indicadores por disciplina, curso ou instituição. Essas informações serão disponibilizadas em um dashboard, sem qualquer possibilidade de identificação individual dos usuários.

Além disso, o sistema será estruturado de forma a garantir a integridade dos dados coletados, utilizando mecanismos que evitem duplicidade de registros, especialmente nos casos em que o usuário optar pelo compartilhamento de suas informações.

Dessa forma, a solução equilibra três pilares principais: análise individual de desempenho, apoio ao planejamento acadêmico e geração de conhecimento coletivo, sempre mantendo o foco na segurança e anonimato dos usuários.

## 1.5. Diferenciais

O MeuCRG se destaca por integrar funcionalidades de análise acadêmica com um forte compromisso com a privacidade dos usuários, abordando limitações comuns em sistemas tradicionais.

Um dos principais diferenciais do sistema é a possibilidade de simulação do CRG com base em disciplinas futuras, permitindo que o estudante visualize cenários hipotéticos e utilize essas informações para planejar seu desempenho acadêmico de forma mais estratégica.

Outro ponto central é a garantia de anonimato. O sistema foi projetado para não depender de dados pessoais identificáveis, utilizando mecanismos como identificação por hash e tornando o compartilhamento de informações totalmente opcional. Essa abordagem incentiva a participação dos usuários sem comprometer sua privacidade.

Além disso, o MeuCRG possibilita a construção de uma base de dados coletiva que viabiliza a geração de análises agregadas sobre o desempenho acadêmico. Diferente de sistemas institucionais, essas informações são apresentadas de forma acessível e útil para os estudantes, contribuindo para uma melhor compreensão do contexto das disciplinas e cursos.