# Proposta temporária de decisões — Requisitos SMS

> **Status:** proposta para revisão. Estas decisões são configurações plausíveis para fechar as questões em aberto do documento de requisitos; ainda não devem ser tratadas como decisões institucionais aprovadas.
> Esses requisitos serão usados por enquanto porque há uma urgência para terminar a versão inicial do projeto e estamos sem contato com o time, e podemos mudar depois caso necessário.

## 1. Turmas, dias e horários

- O curso define a oferta e seus dias/horários previstos. Cada turma herda essa configuração ao ser criada.
- O coordenador pode ajustar os dias e horários da turma, desde que permaneçam dentro do período do curso e não conflitem com a programação cadastrada para a oferta. Se a instituição precisar de uma turma com calendário diferente, deve criar ou ajustar a oferta do curso antes.
- Um curso não ocorre necessariamente todos os dias: as aulas acontecem apenas nas datas e horários programados para a turma.
- A carga horária total do curso deve ser compatível com a soma das sessões programadas. O sistema deve alertar o coordenador sobre divergências, sem alterar a carga horária automaticamente.

## 2. Situação e notas do aluno

- A situação do aluno é exibida com base na **média final e na frequência**, não em cada nota individual.
- Valores padrão sugeridos: aprovado com média final igual ou superior a 7,0 e frequência igual ou superior a 75%; reprovado se não atingir um dos critérios; em andamento enquanto houver avaliações ou aulas pendentes.
- O tipo de avaliação, pesos e nota mínima devem ser configuráveis por curso. Se não houver pesos definidos, as avaliações têm peso igual.
- A secretaria e o coordenador podem consultar a situação; o professor registra as notas; o aluno consulta suas próprias notas e situação.

## 3. Correção de frequência

- O professor responsável pela turma pode corrigir os registros da própria turma.
- Toda correção deve registrar valor anterior e novo, usuário, data/hora e justificativa, ficando disponível na auditoria.
- Sugestão de controle: permitir correção direta até 7 dias após a aula. Depois desse prazo, a alteração deve ser solicitada pelo professor e aprovada pela secretaria.
- Administrador não deve alterar frequência rotineiramente; eventual correção excepcional também exige justificativa e auditoria.

## 4. Modelos de documentos

- A secretaria cadastra e mantém modelos oficiais versionados; o administrador configura a identidade institucional global (logo, nome, assinatura e cabeçalho/rodapé).
- **Declaração de participação:** confirma participação, curso/atividade e período, sem afirmar conclusão ou aprovação.
- **Declaração de conclusão:** confirma conclusão e informa carga horária e período, se esse tipo for adotado pela instituição.
- **Certificado de curso:** comprova conclusão/aprovação, com nome do participante, título, carga horária, período, instituição, data de emissão e assinaturas aplicáveis.
- **Certificado de palestra:** comprova presença validada, com nome do participante, título da palestra, palestrante, data, carga horária/duração e data de emissão.
- A secretaria seleciona o modelo apropriado e confere os dados antes da emissão. O PDF emitido deve preservar a versão do modelo usada.
- Os modelos e campos finais precisam ser conferidos com a secretaria antes de produção.

## 5. Gestor, lotação e cargo

- Não criar um perfil de sistema "gestor" nesta versão: ele não aparece como perfil operacional na cópia do protótipo.
- Manter lotação/unidade e categoria/cargo como dados cadastrais auxiliares, usados para filtros e relatórios.
- Não bloquear inscrições automaticamente por lotação/cargo até que a instituição defina critérios objetivos por curso. Se um curso tiver público elegível restrito, o coordenador configura os critérios e a secretaria valida a inscrição.
- Aprovação de inscrição continua sendo responsabilidade da secretaria. Aprovação por gestor fica fora do escopo inicial.

## 6. Limite de 40 horas de ausência por mês

- Interpretar o limite como acompanhamento de **horas de ausência efetivamente registradas**, por aluno e por mês-calendário, somadas entre cursos.
- O sistema não deve bloquear uma inscrição por faltas futuras. Deve exibir alerta ao atingir 32 horas (80% do limite) e sinalizar excesso ao ultrapassar 40 horas.
- A secretaria e o coordenador podem consultar os alertas; o professor registra a frequência. O excesso gera análise administrativa, não reprovação automática em todos os cursos.
- A regra de certificação de cada curso continua sendo aplicada separadamente, incluindo o mínimo de 75% de frequência.

## 7. Materiais de palestras

- Permitir ao palestrante autorizado anexar, substituir e remover materiais de suas palestras enquanto a palestra estiver em preparação.
- Materiais publicados ficam disponíveis para download aos alunos inscritos na palestra e ao próprio palestrante. A secretaria pode administrar os materiais.
- Exigir autenticação e autorização por palestra; não disponibilizar os arquivos publicamente. Registrar inclusão, substituição e remoção em auditoria.
- Materiais de cursos continuam visíveis somente aos alunos inscritos/aprovados na turma correspondente, ao professor responsável e à secretaria/coordenador autorizados.

## 8. Dashboard e relatórios

- Cartões do dashboard do coordenador:
  - cursos e turmas em andamento;
  - inscrições aguardando decisão da secretaria;
  - turmas próximas do limite de vagas;
  - aulas próximas e frequência pendente de lançamento;
  - alunos com frequência abaixo de 75% ou próximos do limite mensal de ausência.
- Relatórios da secretaria e do coordenador devem incluir palestras por período, inscrições, vagas ocupadas, presença validada, ausências e certificados emitidos.
- Filtros mínimos: período, curso/projeto ou palestra, turma, situação e unidade/setor quando aplicável.
- Indicadores devem respeitar as permissões do perfil e apresentar a data/período usado no cálculo.

## 9. Credenciais do administrador de demonstração

- Criar o usuário inicial por seed/configuração de implantação, com e-mail `admin@espfor.demo` apenas em ambiente de demonstração.
- Não gravar uma senha padrão fixa no código nem publicar credenciais administrativas no repositório. Definir a senha inicial por variável de ambiente ou segredo de implantação e exigir troca no primeiro acesso.
- Em produção, desabilitar contas e senhas de demonstração; criar o primeiro administrador por procedimento seguro de implantação.

## 10. Estados e transições

### Inscrição em curso

`Solicitada → Aprovada | Recusada`

- A secretaria decide; recusa exige justificativa.
- Uma inscrição aprovada pode ser cancelada antes do início do curso, com liberação da vaga e registro do cancelamento.
- Após a inclusão em turma, alterações devem preservar o histórico e ser feitas por usuário autorizado.

### Documento solicitado

`Solicitado → Em análise → Aprovado/Emitido | Recusado`

- A recusa exige justificativa.
- Documento emitido não é editado silenciosamente. Correção deve gerar nova versão, manter a anterior no histórico e registrar o motivo.

### Turma

`Planejada → Inscrições abertas → Em andamento → Concluída`

- Também pode ser `Cancelada`, com justificativa e notificação aos inscritos.
- A abertura/fechamento de inscrições respeita o período definido no curso; uma turma não aceita alunos acima do limite de vagas.

### Presença em palestra

`Não registrada → PIN registrado → Validada como Presente | Marcada como Ausente`

- A secretaria valida a lista. Apenas status **Presente** habilita emissão do certificado.
- Manter no máximo um registro por CPF e palestra. Tentativas repetidas não criam registros adicionais.

## 11. Frequência e carga horária

- Calcular frequência por horas: `horas de presença ÷ horas de aulas realizadas × 100`.
- Aulas futuras não entram no denominador. Cada sessão tem duração definida; presença/ausência é registrada por sessão.
- Para cursos concluídos, o denominador corresponde à carga horária efetivamente ministrada. Sessões canceladas não contam.
- A tela deve mostrar percentual, horas presentes, horas ausentes e aulas consideradas, para tornar o cálculo verificável.

## 12. Inscrição em palestra e vagas

- O modal de inscrição verifica vagas no momento da confirmação e impede exceder a capacidade.
- A inscrição permanece aberta até o limite de vagas ou até a data/hora de encerramento configurada pela secretaria, o que ocorrer primeiro.
- O aluno pode cancelar até 24 horas antes do início, liberando a vaga. Depois desse prazo, deve solicitar cancelamento à secretaria.
- Não adotar lista de espera na primeira versão; quando lotada, a palestra aparece como sem vagas.
- A confirmação e o cancelamento geram notificação ao aluno.

## 13. Requisitos não funcionais sugeridos

- **Autenticação:** senhas armazenadas com hash seguro; política mínima de senha definida pela instituição; recuperação de senha por e-mail verificado; encerramento de sessão após 30 minutos de inatividade; limitação de tentativas de login.
- **Autorização:** validar perfil e vínculo com curso/turma/palestra no servidor, não apenas ocultar ações na interface.
- **Backup:** backup diário criptografado, retenção mínima de 30 dias e teste trimestral de restauração.
- **Privacidade/LGPD:** coletar apenas dados necessários; restringir documentos de identidade a usuários autorizados; armazenar arquivos de forma privada e protegida; registrar acesso/alterações; definir aviso de privacidade, base legal, prazo de retenção e procedimento de descarte com a instituição.
- **Acessibilidade:** seguir WCAG 2.1 nível AA como meta, com navegação por teclado, rótulos acessíveis, contraste adequado e mensagens de erro compreensíveis.
- **Auditoria:** registrar ator, ação, entidade, data/hora e alterações relevantes; impedir edição por usuários comuns; retenção mínima sugerida de 5 anos, sujeita à política institucional e às obrigações legais.
- **Disponibilidade e desempenho:** meta inicial de 99,5% de disponibilidade mensal, excluídas manutenções anunciadas; páginas comuns devem responder em até 3 segundos sob carga normal. Validar metas com a equipe de infraestrutura.

## 14. Decisões que ainda exigem validação institucional

As propostas acima fecham as ambiguidades para planejamento, mas dependem de confirmação da ESPFOR antes de serem incorporadas como requisitos aprovados:

1. Nota mínima, pesos de avaliação e existência de declaração de conclusão.
2. Prazo de 7 dias para correção direta de frequência e aprovação posterior pela secretaria.
3. Interpretação do limite de 40 horas, alerta em 32 horas e consequência administrativa do excesso.
4. Público autorizado a baixar materiais de palestras e cursos.
5. Cartões e indicadores do dashboard/relatórios.
6. Prazo de cancelamento de palestra de 24 horas e ausência de lista de espera.
7. Política de senha/sessão, metas de disponibilidade/desempenho e retenção de auditoria por 5 anos.
8. Modelos oficiais, assinaturas e campos obrigatórios dos documentos.
