# Documento de Requisitos do Sistema — ESPFOR / SMS

## 1. Visão geral do sistema

O sistema substitui o processo manual atual, no qual a responsável:

- recebe e cadastra projetos e cursos;
- cadastra coordenadores, professores/tutores, alunos/participantes;
- realiza inscrições;
- registra frequência;
- organiza documentos em pastas no computador;
- gera certificados e declarações manualmente;
- analisa documentação e frequência;
- produz relatórios para a secretaria.

A ideia principal é centralizar esse processo em um sistema, permitindo que cada perfil tenha acesso às funcionalidades necessárias.

### 1.1 Objetivo principal

Digitalizar e centralizar o gerenciamento de projetos, cursos, turmas, alunos, inscrições, frequência, documentação e certificação, reduzindo atividades manuais e permitindo que o próprio aluno solicite, acompanhe e baixe seus documentos. A emissão continua sendo realizada pela secretaria.

## 2. Perfis de usuários

| Perfil | Função principal | Login de demonstração | Senha |
|---|---|---|---|
| Aluno | Inscrever-se, acompanhar sua participação, visualizar frequência e notas e obter documentos | aluno@espfor.demo | Qualquer senha |
| Coordenador | Cadastrar e gerenciar projetos, cursos e turmas | coordenador@espfor.demo | Qualquer senha |
| Professor | Registrar frequência, lançar notas e disponibilizar materiais | professor@espfor.demo | Qualquer senha |
| Secretaria | Validar informações e documentos, aprovar inscrições, emitir documentos, gerenciar palestras e gerar relatórios | secretaria@espfor.demo | Qualquer senha |
| Palestrante | Participar das palestras vinculadas, gerenciar materiais e obter seu certificado | palestrante@espfor.demo | Qualquer senha |
| Administrador | Gerenciar contas, parâmetros institucionais, tabelas auxiliares, auditoria e relatórios gerenciais | Não informado | Não informado |

O primeiro administrador é pré-cadastrado diretamente na base de dados do sistema (seed inicial).

Os logins acima são de **demonstração** e aceitam qualquer senha somente em ambiente de demonstração. Em produção, são obrigatórias credenciais reais e política de senha. As credenciais de demonstração do administrador ainda devem ser definidas (ver §9).

## 3. Módulos do sistema

### 3.1. Autenticação e usuários
- Login para todos os perfis.
- Cadastro de usuários (aluno, professor e palestrante) com aprovação do coordenador ou da secretaria. O palestrante realiza seu próprio cadastro e aguarda a aprovação do coordenador; o coordenador e a secretaria validam os documentos de identificação enviados pelos alunos.
- Controle de acesso por perfil.
- Ativação, bloqueio e redefinição de acesso pelo administrador.

### 3.2. Projetos
- Cadastro pelo coordenador.
- Visualização pelo coordenador e pela secretaria.
- Edição e gerenciamento dos cursos vinculados pelo coordenador.
- Um projeto pode possuir vários cursos, inclusive o mesmo curso ministrado em dias diferentes.

### 3.3. Cursos
- Cadastro pelo coordenador, com vinculação opcional a projeto.
- Cursos/oficinas avulsos não exigem projeto e podem ter duração curta (uma manhã ou um dia).
- Gerenciamento pelo coordenador: edição das informações, definição do período de inscrição e inclusão de turmas.
- Visualização pela secretaria, sem permissão para cadastrar.

### 3.4. Alunos
- Cadastro com e-mail institucional e aprovação do coordenador/secretaria.
- Dados pessoais e envio de documentos de identificação.
- Histórico de inscrições, frequências e notas por curso.
- Inscrição em múltiplos cursos, em horários diferentes, respeitando o limite de 40 horas/mês de ausência.

### 3.5. Inscrições
- Visualização dos cursos disponíveis pelo aluno.
- Solicitação de inscrição pelo aluno.
- Aprovação ou recusa pela secretaria conforme a quantidade de vagas.
- Visualização e gerenciamento dos inscritos pelo coordenador e pela secretaria.

### 3.6. Turmas
- Criação de turmas associadas a um curso.
- Composição a partir da lista de alunos aprovados pela secretaria.
- Listagem dos alunos da turma e filtro por curso.
- Inclusão de alunos enquanto houver vaga disponível.

### 3.7. Frequência e notas
- Registro diário da frequência pelo professor.
- Lançamento de notas por tipo de avaliação.
- Consulta da frequência, do percentual de participação e das notas.
- Validação da frequência para fins de certificação.

### 3.8. Documentação
- Solicitação de declarações e certificados pelo aluno.
- Aprovação, envio do documento preenchido ou recusa com justificativa pela secretaria.
- Cadastro de documentos oficiais pela secretaria.
- Visualização e download dos documentos pelo aluno.

### 3.9. Relatórios
- Relatórios gerais, de alunos, inscrições, frequência e certificações.
- Relatórios por período para coordenador e secretaria.
- Relatórios gerenciais consolidados para o administrador.

### 3.10. Validação
- Análise e validação da documentação dos alunos.
- Validação dos requisitos de certificação.
- Aprovação ou recusa de cadastros e inscrições.
- Registro de auditoria das ações realizadas.

### 3.11. Materiais didáticos
- Inclusão de materiais pelo professor, por curso e turma.
- Inclusão e gestão de slides e materiais pelo palestrante, por palestra.
- Visualização e download dos materiais pelo aluno.

### 3.12. Palestras
- Cadastro e divulgação pela secretaria.
- Inscrição do aluno por modal rápido.
- Controle de presença por Código PIN.
- Emissão de certificados em PDF.
- Painel "Minhas Palestras" para o palestrante.

### 3.13. Notificações e lembretes
- Central de notificações pelo sininho.
- Lembretes enviados pela secretaria para aluno, professor e palestrante.
- Lembretes automáticos para alunos e palestrantes vinculados a palestras.
- Aviso de documentos disponíveis para download.

### 3.14. Administração e configurações
- Gestão de contas de coordenadores, secretários e administradores.
- Configuração de parâmetros institucionais globais.
- Gestão de tabelas auxiliares.
- Consulta de logs de auditoria.
- Telas de configurações de perfil para professor e palestrante.

### 3.15. Dashboard
- Cartões informativos para o coordenador.
- Mini banners de palestras com inscrições abertas para o aluno.
- Card "Minhas Palestras" para o palestrante.

## 4. Requisitos funcionais

### RF01 — Autenticação
O sistema deve permitir que os usuários realizem login utilizando suas credenciais de acesso, incluindo todos os perfis e o administrador.

### RF02 — Controle de acesso
O sistema deve controlar o acesso às funcionalidades de acordo com o perfil do usuário:

- o aluno não pode cadastrar cursos;
- o professor pode registrar frequência, lançar notas e adicionar materiais;
- o coordenador pode cadastrar projetos, cursos e turmas;
- a secretaria pode aprovar inscrições, validar documentação, emitir documentos e acessar relatórios;
- o administrador pode gerenciar contas, configurações, auditoria e relatórios gerenciais.

### RF03 — Cadastro e gestão de projetos
O sistema deve permitir que o coordenador cadastre, edite e gerencie projetos. O projeto pode possuir:

- nome;
- responsável;
- descrição;
- período;
- situação;
- cursos vinculados.

Um projeto pode possuir vários cursos, inclusive o mesmo curso ministrado em dias diferentes.

### RF04 — Cadastro e gestão de cursos
O sistema deve permitir que o coordenador cadastre cursos com:

- nome do curso;
- carga horária;
- quantidade de vagas;
- descrição para o catálogo;
- data inicial e final;
- vinculação opcional a projeto (quando vinculado, selecionar o projeto);
- dias e horários do curso.

O sistema deve permitir editar as informações do curso, definir o período de inscrição e adicionar novas turmas. A secretaria pode visualizar os cursos, mas não pode cadastrá-los.

### RF05 — Cadastro de aluno
O sistema deve permitir o cadastro de alunos com e-mail institucional, seguido de aprovação do coordenador ou da secretaria. O aluno deve enviar documentos como identidade ou CNH.

### RF06 — Cadastro e gestão de turmas
O sistema deve permitir que o coordenador crie turmas com:

- nome da turma;
- curso associado, selecionando os alunos aprovados pela secretaria;
- dias da semana;
- horários das aulas;
- sala ou ambiente;
- período inicial e final;
- limite de vagas.

O sistema deve permitir visualizar as turmas filtrando por curso, consultar informações dos alunos em cada turma e adicionar alunos enquanto houver vaga.

### RF07 — Inscrição em curso
O sistema deve permitir que o aluno visualize os cursos disponíveis e solicite sua inscrição em um ou mais cursos. A secretaria deve aprovar ou recusar a solicitação conforme a quantidade de vagas, com justificativa em caso de recusa. Quando aplicável, a validação de lotação/cargo e categoria profissional utiliza as tabelas auxiliares (RF26).

### RF08 — Gerenciamento das inscrições
O sistema deve permitir que usuários autorizados visualizem e gerenciem os alunos inscritos em cada curso ou turma. O fluxo é: coordenador cria o curso → aluno solicita inscrição → secretaria aprova conforme as vagas → coordenador cria a turma com os alunos aprovados, vinculada ao curso.

### RF09 — Registro de frequência e notas
O sistema deve permitir o registro diário da frequência dos alunos. O professor deve selecionar o curso e a turma para registrar a presença e lançar as notas conforme o tipo de avaliação.

### RF10 — Consulta de frequência e notas
O sistema deve permitir consultar a frequência dos alunos e o percentual de participação nas atividades. O aluno deve visualizar suas frequências e notas conforme o curso cursado.

### RF11 — Validação da frequência
O sistema deve permitir que usuários autorizados analisem a frequência dos alunos para verificar o cumprimento dos requisitos necessários à certificação.

### RF12 — Solicitação e emissão de declarações
O sistema deve permitir a geração de declaração de participação/conclusão. O aluno pode solicitar a declaração; a secretaria aprova e envia o documento preenchido ou recusa a solicitação, explicando o motivo. A secretaria também pode cadastrar documentos oficiais.

### RF13 — Solicitação e emissão de certificados
O sistema deve permitir a geração do certificado do aluno quando os critérios de certificação forem atendidos. O aluno pode solicitar o certificado; a secretaria aprova e envia o documento preenchido ou recusa a solicitação, explicando o motivo.

### RF14 — Acesso e download de documentos
O sistema deve permitir que o aluno visualize e obtenha seus certificados e declarações diretamente pelo sistema. Quando a secretaria aprovar um documento, o aluno deve receber notificação pelo sininho e poder baixá-lo.

### RF15 — Validação de documentação
O sistema deve permitir que a secretaria analise, valide ou recuse os documentos de identificação enviados pelos alunos. O coordenador também deve validar os documentos enviados pelos alunos.

### RF16 — Relatórios
O sistema deve permitir que a secretaria e o coordenador gerem e baixem relatórios por período, relacionados a projetos, cursos, alunos, inscrições, frequência e certificações.

### RF17 — Materiais didáticos
O sistema deve permitir que o professor adicione materiais selecionando o curso e a turma, e que o palestrante anexe e gerencie slides e materiais de suas palestras. O aluno deve visualizar e baixar os materiais dos cursos em que está inscrito.

### RF18 — Notificações e lembretes
O sistema deve disponibilizar notificações pelo sininho para alunos e palestrantes. A secretaria deve poder enviar lembretes para aluno, professor e palestrante, além de lembretes automáticos para alunos e palestrantes vinculados a palestras.

### RF19 — Cadastro e divulgação de palestras
A secretaria deve poder cadastrar palestras com título, data, horário, local/link, limite de vagas e vinculação a um palestrante aprovado. A secretaria também deve poder divulgar as palestras.

### RF20 — Inscrição em palestra
O aluno deve visualizar mini banners de palestras com inscrições abertas no dashboard e inscrever-se por meio de modal de confirmação rápida, com dados pré-preenchidos do cadastro e seleção de Unidade de Saúde/Setor.

### RF21 — Registro de presença em palestra
A secretaria deve gerenciar o Código de Presença (PIN) da palestra e liberar o registro para os alunos. O aluno deve registrar sua presença inserindo o PIN divulgado, limitado a um único registro por CPF logado. A secretaria deve validar manualmente a lista de presença.

### RF22 — Certificado de palestra
A secretaria deve emitir e enviar os certificados das palestras em PDF para o palestrante e exclusivamente para os alunos com status "Presente". O aluno e o palestrante devem visualizar e baixar o certificado na área de documentos/certificados.

### RF23 — Configurações de perfil
O sistema deve disponibilizar tela de configurações de perfil para professor e palestrante.

### RF24 — Gestão de contas e acessos
O administrador deve cadastrar, editar e gerenciar contas de coordenadores, secretários e outros administradores. Deve ativar, bloquear ou redefinir o acesso (senha/perfil) de qualquer usuário em caso de desligamento ou troca de setor.

### RF25 — Parâmetros institucionais globais
O administrador deve configurar logo oficial, nome da instituição, dados do diretor/gestor para assinatura e modelos base de cabeçalho e rodapé de documentos.

### RF26 — Tabelas auxiliares
O administrador deve cadastrar e gerenciar tabelas auxiliares do sistema, como lista de Unidades de Saúde/Setores, Categorias Profissionais e Tipos de Avaliação.

### RF27 — Logs de auditoria
O administrador deve visualizar o histórico de aprovações de cadastro, validações de documentos e emissões de certificados, informando qual usuário realizou a ação e a data/hora.

### RF28 — Relatórios gerenciais consolidados
O administrador deve visualizar relatórios gerenciais de todo o sistema, com total de cursos, palestras, alunos certificados e indicadores gerais por período.

### RF29 — Dashboard
O coordenador deve visualizar as informações dos cartões do dashboard. O aluno deve visualizar mini banners de palestras com inscrições abertas. O palestrante deve visualizar o card "Minhas Palestras", com título, data, horário, local/link e total de alunos inscritos.

## 5. Histórias de usuário

### Aluno

**HU01 — Realizar inscrição**  
Como aluno, quero visualizar os cursos disponíveis e realizar minha inscrição, para participar dos cursos de meu interesse sem realizar o processo manualmente.

**HU02 — Consultar inscrição**  
Como aluno, quero visualizar minhas inscrições, para acompanhar os cursos nos quais estou inscrito.

**HU03 — Consultar frequência e notas**  
Como aluno, quero visualizar minha frequência e minhas notas, para acompanhar minha participação no curso.

**HU04 — (Removida) Registrar minha frequência**  
Resolvido com base no protótipo: a frequência dos cursos é registrada pelo professor (RF09) e o aluno apenas a consulta (HU03). O registro feito pelo próprio participante aplica-se somente à presença em palestras, por PIN (RF21).

**HU05 — Emitir declaração**  
Como aluno, quero solicitar e obter minha declaração diretamente pelo sistema, para não depender de processo manual e acompanhar a aprovação da secretaria.

**HU06 — Emitir certificado**  
Como aluno, quero solicitar e obter meu certificado diretamente pelo sistema, após cumprir os requisitos do curso, acompanhando a aprovação e o envio pela secretaria.

**HU07 — Visualizar documentos**  
Como aluno, quero visualizar e baixar meus certificados e declarações, para acessar meus documentos sempre que necessário.

**HU08 — Solicitar documentos com retorno**  
Como aluno, quero receber o documento aprovado ou a justificativa da recusa, para saber o motivo e providenciar o necessário.

**HU09 — Visualizar e baixar materiais**  
Como aluno, quero visualizar e baixar os materiais dos cursos em que estou inscrito, para apoiar meu estudo.

**HU10 — Inscrever-me em palestra**  
Como aluno, quero me inscrever em uma palestra pelo modal rápido, com meus dados já preenchidos, para agilizar minha participação.

**HU11 — Registrar presença em palestra**  
Como aluno, quero registrar minha presença informando o PIN divulgado, para comprovar minha participação na palestra.

**HU12 — Obter certificado de palestra**  
Como aluno, quero baixar meu certificado de palestra em PDF após a validação da presença, para comprovar minha participação.

**HU13 — Receber notificações**  
Como aluno, quero receber pelo sininho avisos sobre inscrições, documentos aprovados, materiais e palestras, para ficar atualizado.

### Coordenador

**HU14 — Cadastrar projeto**  
Como coordenador, quero cadastrar projetos, para organizar e gerenciar as atividades realizadas pela instituição.

**HU15 — Cadastrar e gerenciar curso**  
Como coordenador, quero cadastrar cursos vinculados ou não a projetos e definir o período de inscrição, para disponibilizá-los aos alunos.

**HU16 — Criar turma**  
Como coordenador, quero criar turmas para os cursos, para organizar os alunos participantes.

**HU17 — Visualizar alunos**  
Como coordenador, quero visualizar os alunos inscritos em cada turma, para acompanhar a composição das turmas.

**HU18 — Acompanhar frequência**  
Como coordenador, quero acompanhar a frequência dos alunos, para verificar a participação nas atividades dos cursos.

**HU19 — Aprovar ou recusar cadastros**  
Como coordenador, quero aprovar ou recusar o cadastro de alunos, professores e palestrantes, para controlar o acesso ao sistema.

**HU20 — Adicionar aluno à turma**  
Como coordenador, quero adicionar um aluno a uma turma enquanto houver vaga, para completar a composição da turma.

**HU21 — Gerar relatórios**  
Como coordenador, quero gerar e baixar relatórios por período, para acompanhar as atividades do sistema.

### Professor

**HU22 — Visualizar turma**  
Como professor, quero visualizar os alunos da minha turma, para registrar e acompanhar a frequência dos participantes.

**HU23 — Registrar frequência**  
Como professor, quero registrar a frequência dos alunos diariamente, para manter o controle de participação atualizado.

**HU24 — Corrigir frequência**  
Como professor, quero corrigir um registro de frequência realizado incorretamente, para manter os dados dos alunos corretos. A forma dessa correção ainda deve ser definida.

**HU25 — Lançar notas**  
Como professor, quero lançar as notas dos alunos conforme o tipo de avaliação, para registrar o desempenho dos participantes.

**HU26 — Adicionar materiais**  
Como professor, quero adicionar materiais selecionando o curso e a turma, para que os alunos possam consultá-los.

**HU27 — Configurar perfil**  
Como professor, quero acessar a tela de configurações do meu perfil, para manter meus dados atualizados.

### Secretaria

**HU28 — Consultar informações**  
Como secretária, quero consultar informações de alunos, cursos, inscrições e frequência, para realizar o acompanhamento administrativo.

**HU29 — Aprovar inscrições**  
Como secretária, quero aprovar ou recusar a inscrição de um aluno em um curso conforme as vagas, para controlar a ocupação das turmas.

**HU30 — Visualizar projetos e cursos**  
Como secretária, quero visualizar projetos e cursos sem cadastrá-los, para consultar as informações necessárias ao meu trabalho.

**HU31 — Visualizar turmas**  
Como secretária, quero visualizar as turmas filtrando por curso, para acompanhar a composição das turmas.

**HU32 — Validar documentação**  
Como secretária, quero analisar, validar ou recusar a documentação dos alunos, para garantir que os documentos estejam corretos antes da emissão.

**HU33 — Validar certificação**  
Como secretária, quero validar os requisitos para certificação, para garantir que somente alunos aptos recebam o certificado.

**HU34 — Enviar documentos**  
Como secretária, quero enviar declarações e certificados conforme os critérios ou recusar com justificativa, para formalizar a situação do aluno.

**HU35 — Cadastrar documentos oficiais**  
Como secretária, quero cadastrar documentos oficiais, como declarações e certificados, para padronizar as emissões.

**HU36 — Gerar relatórios**  
Como secretária, quero gerar relatórios gerais por período, para acompanhar projetos, cursos, alunos, frequência e certificações.

**HU37 — Enviar lembretes**  
Como secretária, quero enviar lembretes para aluno, professor e palestrante, para manter todos informados.

**HU38 — Cadastrar e divulgar palestras**  
Como secretária, quero cadastrar e divulgar palestras, para disponibilizar as atividades aos alunos.

**HU39 — Gerenciar PIN e presença**  
Como secretária, quero gerenciar o PIN da palestra, liberar o registro e validar a lista de presença, para controlar a participação dos alunos.

**HU40 — Emitir certificados de palestra**  
Como secretária, quero emitir e enviar certificados em PDF para o palestrante e para os alunos presentes, para comprovar a participação.

### Palestrante

**HU41 — Consultar palestras**  
Como palestrante, quero visualizar no dashboard as palestras às quais fui vinculado, com título, data, horário, local/link e total de alunos inscritos, para ter as informações necessárias sobre minha participação.

**HU42 — Gerenciar materiais da palestra**  
Como palestrante, quero anexar e gerenciar slides e materiais vinculados às minhas palestras, para compartilhar o conteúdo com os participantes.

**HU43 — Receber notificações**  
Como palestrante, quero receber notificações e lembretes enviados pela secretaria pelo sininho, para ficar informado sobre minhas palestras.

**HU44 — Obter certificado de palestra**  
Como palestrante, quero visualizar e baixar meu certificado em PDF após a emissão pela secretaria, para comprovar minha participação.

**HU45 — Configurar perfil**  
Como palestrante, quero acessar a tela de configurações do meu perfil, para manter meus dados atualizados.

### Administrador

**HU46 — Gerenciar contas**  
Como administrador, quero cadastrar, editar e gerenciar contas de coordenadores, secretários e administradores, para manter os acessos organizados.

**HU47 — Controlar acessos**  
Como administrador, quero ativar, bloquear ou redefinir o acesso de usuários, para tratar desligamentos e trocas de setor.

**HU48 — Configurar parâmetros institucionais**  
Como administrador, quero configurar logo, nome da instituição, dados do gestor e modelos de documentos, para padronizar as emissões do sistema.

**HU49 — Gerenciar tabelas auxiliares**  
Como administrador, quero gerenciar Unidades de Saúde/Setores, Categorias Profissionais e Tipos de Avaliação, para manter os dados de apoio atualizados.

**HU50 — Consultar auditoria**  
Como administrador, quero consultar os logs de auditoria, para saber quem realizou cada aprovação, validação ou emissão e quando isso ocorreu.

**HU51 — Visualizar relatórios gerenciais**  
Como administrador, quero visualizar relatórios consolidados de todo o sistema, para acompanhar indicadores gerais por período.

## 6. Requisitos não funcionais

### RNF01 — Armazenamento
O sistema deve armazenar os dados de forma centralizada, permitindo que usuários autorizados acessem as informações de acordo com seu perfil.

### RNF02 — Segurança
O sistema deve garantir que cada usuário tenha acesso somente às funcionalidades e informações permitidas ao seu perfil.

### RNF03 — Disponibilidade
O sistema deve permitir o acesso aos dados sem depender exclusivamente do computador utilizado atualmente para armazenar os arquivos.

### RNF04 — Integridade
O sistema deve garantir a integridade dos registros de frequência, inscrições, alunos e certificações.

### RNF05 — Usabilidade
O sistema deve possuir uma interface simples e intuitiva, permitindo que usuários com diferentes níveis de conhecimento tecnológico utilizem suas funcionalidades.

## 7. Processos principais

### Processo 1 — Curso
Coordenador: Projeto → Curso → Inscrições → Alunos aprovados → Turma

Fluxo de inscrição: o coordenador cria o curso; o aluno solicita a inscrição; a secretaria aprova conforme a quantidade de vagas; o coordenador cria a turma com os alunos aprovados, vinculada ao curso.

### Processo 2 — Frequência
Professor: Turma → Alunos → Frequência diária → Percentual de frequência → Validação

### Processo 3 — Certificação
Sistema + Secretaria + Aluno: Frequência + requisitos → Validação → Certificado/Declaração → Aluno acessa o documento

### Processo 4 — Palestras
Secretaria: cadastro e divulgação → Aluno: inscrição → Secretaria: liberação do PIN → Aluno: registro de presença → Secretaria: validação da lista e emissão → Aluno e palestrante: download do certificado

## 8. Regras e decisões definidas

- Um projeto pode possuir vários cursos, inclusive o mesmo curso ministrado em dias diferentes.
- Um curso ou oficina não precisa obrigatoriamente pertencer a um projeto; pode ser avulso e ter duração curta, como uma manhã ou um dia.
- O aluno é cadastrado com e-mail institucional; quando aplicável, lotação/cargo e categoria profissional são conferidos pelas tabelas auxiliares (RF26).
- A aprovação da inscrição em cursos é feita pela secretaria conforme a quantidade de vagas, com justificativa em caso de recusa.
- A certificação considera 75% de frequência, calculada sobre a carga horária do curso/oficina, a validação da documentação pelo coordenador e/ou pela secretaria e a aprovação da emissão pela secretaria, para garantir conformidade de atividade e frequência.
- Um aluno pode inscrever-se em vários cursos ao mesmo tempo, desde que em horários diferentes e sem ultrapassar o limite máximo de 40 horas/mês de ausência.
- Declarações e certificados são documentos distintos, emitidos conforme os critérios definidos e enviados pela secretaria.
- A recusa de documentos ou solicitações deve ser sempre acompanhada do motivo.
- O registro de presença em palestra é feito por PIN, com no máximo um registro por CPF, e apenas alunos com status "Presente" recebem o certificado.
- Turmas são criadas a partir dos alunos aprovados pela secretaria e respeitam o limite de vagas.
- Declarações e certificados são emitidos manualmente pela secretaria: o aluno solicita, a secretaria aprova e envia o documento preenchido ou recusa com justificativa; o aluno acompanha e baixa o documento (protótipo, perfis Aluno e Secretaria).
- O cadastro de alunos, professores e palestrantes é aprovado pelo coordenador ou pela secretaria; os documentos de identificação são validados pelo coordenador e pela secretaria.
- A frequência dos cursos é registrada pelo professor. O registro de presença feito pelo próprio participante ocorre somente em palestras, por PIN, com no máximo um registro por CPF.

## 9. Questões em aberto

Itens decididos com base no protótipo (emissão manual pela secretaria, registro de frequência pelo professor, aprovação de cadastros e papéis de coordenador/secretaria) foram movidos para a seção 8.

- Os dias da turma devem seguir exatamente os dias cadastrados no curso? O curso terá aulas todos os dias ou somente nos dias definidos para a turma?
- A situação do aluno na tela de notas deve aparecer somente para a média?
- O professor poderá corrigir a frequência diretamente ou deverá solicitar alteração?
- Quais são os modelos oficiais de declaração e certificado e como diferenciá-los?
- Definir as credenciais de demonstração do perfil administrador.
- A validação de conta por lotação/cargo (e eventual aprovação por gestor) deve ser mantida? O protótipo não define o perfil "gestor" nem essa regra de inscrição.
- Como monitorar o limite de 40 horas/mês de ausência e o que acontece quando ele é excedido?
- O aluno deve poder baixar slides e materiais das palestras? O protótipo detalha apenas materiais dos cursos.
- Quais cartões compõem o dashboard do coordenador e quais indicadores sobre palestras devem constar nos relatórios de coordenador/secretaria?
- Definir política de senha e sessão, backup, privacidade (LGPD) dos documentos de identidade, acessibilidade e prazo de retenção dos logs de auditoria.
- Enumerar os estados de inscrição, documento, turma e presença em palestra, com as transições permitidas.
- Definir a fórmula do percentual de frequência/participação e os campos obrigatórios de declarações e certificados.
- Definir cancelamento de inscrição em palestra e o controle de vagas no modal rápido.
