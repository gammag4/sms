SolicitacaoCadastroAluno
    id
    dados de aluno
    #documento identificacao (objeto)
    status
    data solicitacao
    data decisao
    #decidida_por
    #motivo_recusa
Aluno
    id
    email
    nome
    #cpf
    data nasc
    #foto (objeto)
    data criacao conta

# TODO
#SolicitacaoDeclaracao
    id
    aluno id
    tipo
    status
    data solicitacao
    data decisao
    #decidida_por
    #motivo_recusa
#Declaracao
    id
    aluno id
    tipo declaracao
    declaracao (objeto)

#SolicitacaoCertificado
    id
    aluno id
    curso id
    status
    data solicitacao
    data decisao
    #decidida_por
    #motivo_recusa
    UNIQUE(aluno id, curso id)
#Certificado
    id
    aluno id
    curso id
    certificado (objeto)
    UNIQUE(aluno id, curso id)

Professor
    id
    nome
#Palestrante
    id
    nome

Horario
    id
    dia semana
    hora inicio
    hora termino
    UNIQUE(dia semana, hora inicio, hora termino)

Projeto
    id
    nome
    descricao
    responsavel (fk de professor)
    periodo
Curso
    id
    nome
    descricao
    carga horaria
    projeto vinculado (pode ser nenhum/null)
    periodo inscricao inicio
    periodo inscricao termino
    data inicio
    data termino
    quantidade vagas
    status oferta (em andamento, cancelada, turma criada)
CursoHorario: lista de horarios do curso
    id
    curso id
    horario id
    UNIQUE(oferta_curso id, horario id)
SolicitacaoInscricaoCurso
    id
    aluno id
    curso id
    status
    data solicitacao
    data decisao
    #decidida_por
    #motivo_recusa
    UNIQUE(aluno id, oferta_curso id)

Turma
    id
    curso id
    professor id
    nome
    local (sala/ambiente)
    data inicio
    data termino
    quantidade vagas
        ?limite de vagas
TurmaHorario: lista de horarios da turma
    id
    turma id
    horario id
    UNIQUE(turma id, horario id)
#TurmaMaterial
    id
    turma id
    material (objeto)
    titulo
    data adicionado

AlunoTurma: alunos associados a quais turmas
    id
    aluno id
    turma id
    UNIQUE(aluno id, turma id)
AlunoTurmaAula: presenças/faltas de alunos em aulas de turmas
    id
    aluno_turma id
    turma_horario id
    data
    status (presente/ausente)
    UNIQUE(aluno_turma id, horario id, data)
Avaliacao: avaliacoes (provas/trabs/deadlines etc)
    id
    turma id
    nome (ex AP1 AP2, Trabalho 1, etc)
    data
Nota: notas do aluno na turma (pras avaliacoes)
    id
    aluno_turma id
    avaliacao id
    nota
    UNIQUE(aluno_turma id, avaliacao id)
