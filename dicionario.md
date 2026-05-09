# Dicionário de Dados – SisGESC

## Módulo Acadêmico

### Tabela: `tb_alunos`

| Campo               | Tipo       | Restrição                        | Descrição                                      | Observação (Uso Analítico)                       |
|----------------------|------------|----------------------------------|------------------------------------------------|--------------------------------------------------|
| pk_cpf               | CHAR(11)   | PRIMARY KEY, CHECK (11 dígitos)  | CPF do aluno (apenas números)                  | Chave natural usada como SK no DW                |
| nome                 | VARCHAR(100) | NOT NULL                       | Nome completo do aluno                         | Dimensão descritiva em relatórios                |
| email                | VARCHAR(100) | NOT NULL, UNIQUE, CHECK (formato válido) | E‑mail único do aluno                | Usado para comunicação e identificação           |
| data_nascimento      | DATE       | NOT NULL, CHECK (≤ data atual)   | Data de nascimento                             | Cálculo de faixa etária; predição de evasão      |
| data_criacao         | TIMESTAMP  | DEFAULT CURRENT_TIMESTAMP        | Data/hora de criação do registro               | Auditoria                                        |
| ultima_atualizacao   | TIMESTAMP  | DEFAULT CURRENT_TIMESTAMP ON UPDATE | Data/hora da última modificação            | Auditoria; análise de mudanças cadastrais        |

### Tabela: `tb_contatos_aluno`

| Campo          | Tipo        | Restrição                                           | Descrição                                      | Observação (Uso Analítico)          |
|----------------|-------------|-----------------------------------------------------|------------------------------------------------|-------------------------------------|
| pk_cpf_aluno   | CHAR(11)    | PK (composta), FK → tb_alunos.pk_cpf                | CPF do aluno                                   | Relacionamento com aluno            |
| pk_telefone    | VARCHAR(15) | PK (composta), CHECK (10 ou 11 dígitos)             | Número de telefone                             | Meio de contato                     |
| tipo_contato   | VARCHAR(15) | NOT NULL, CHECK ('celular','residencial','comercial')| Tipo de telefone                               | Segmentação por canal de contato    |

### Tabela: `tb_cursos`

| Campo               | Tipo         | Restrição                     | Descrição                         | Observação (Uso Analítico)              |
|---------------------|--------------|-------------------------------|-----------------------------------|-----------------------------------------|
| pk_codigo_curso     | VARCHAR(20)  | PRIMARY KEY                   | Código único do curso             | Chave natural; dimensão Curso no DW     |
| nome_curso          | VARCHAR(100) | NOT NULL                      | Nome do curso                     | Atributo descritivo                     |
| duracao_semestres   | INT          | NOT NULL, CHECK (> 0)         | Duração em semestres              | Cálculo de tempo médio de conclusão     |
| carga_horaria_total | DECIMAL(6,2) | NOT NULL                      | Carga horária total do curso      | Indicador de densidade curricular       |

### Tabela: `tb_disciplinas`

| Campo                  | Tipo         | Restrição                                | Descrição                             | Observação (Uso Analítico)            |
|------------------------|--------------|------------------------------------------|---------------------------------------|---------------------------------------|
| pk_codigo_disciplina   | VARCHAR(20)  | PRIMARY KEY                              | Código único da disciplina            | Chave natural                         |
| nome_disciplina        | VARCHAR(100) | NOT NULL                                 | Nome da disciplina                    | Atributo descritivo                   |
| carga_horaria          | DECIMAL(5,2) | NOT NULL, CHECK (> 0)                    | Carga horária da disciplina           | Base para cálculo de carga docente    |
| fk_codigo_curso        | VARCHAR(20)  | FK → tb_cursos.pk_codigo_curso           | Curso ao qual a disciplina pertence   | Relacionamento com dimensão Curso     |

### Tabela: `tb_turmas`

| Campo            | Tipo        | Restrição                                                   | Descrição                              | Observação (Uso Analítico)              |
|------------------|-------------|-------------------------------------------------------------|----------------------------------------|-----------------------------------------|
| pk_codigo_turma  | VARCHAR(20) | PRIMARY KEY                                                 | Código único da turma                  | Chave natural; dimensão Turma no DW     |
| fk_codigo_curso  | VARCHAR(20) | NOT NULL, FK → tb_cursos.pk_codigo_curso                    | Curso da turma                         | Relacionamento com Curso                |
| semestre_ano     | CHAR(6)     | NOT NULL, UNIQUE (com fk_codigo_curso e periodo)            | Semestre e ano (AAAAMM)                | Dimensão temporal; análise de oferta    |
| periodo          | VARCHAR(15) | NOT NULL, CHECK ('matutino','vespertino','noturno'), UNIQUE | Período de funcionamento da turma      | Segmentação por turno                   |

### Tabela: `tb_matriculas`

| Campo           | Tipo        | Restrição                                                   | Descrição                                       | Observação (Uso Analítico)                 |
|-----------------|-------------|-------------------------------------------------------------|-------------------------------------------------|--------------------------------------------|
| pk_cpf_aluno    | CHAR(11)    | PK (composta), FK → tb_alunos.pk_cpf                        | CPF do aluno                                    | Relacionamento com Aluno                   |
| pk_codigo_turma | VARCHAR(20) | PK (composta), FK → tb_turmas.pk_codigo_turma               | Código da turma                                 | Relacionamento com Turma                   |
| data_matricula  | DATE        | NOT NULL, DEFAULT CURRENT_DATE                              | Data da efetivação da matrícula                 | Análise de sazonalidade de matrículas       |
| situacao        | VARCHAR(15) | DEFAULT 'ativa', CHECK ('ativa','trancada','cancelada','concluida') | Situação atual do vínculo                 | Indicador de evasão e conclusão             |
| data_criacao    | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP                                   | Data/hora de criação do registro                | Auditoria                                   |

### Tabela: `tb_notas`

| Campo                | Tipo         | Restrição                                             | Descrição                                       | Observação (Uso Analítico)                   |
|----------------------|--------------|-------------------------------------------------------|-------------------------------------------------|----------------------------------------------|
| pk_cpf_aluno         | CHAR(11)     | PK (composta), FK → tb_matriculas                     | CPF do aluno                                    | Relacionamento com Aluno                     |
| pk_codigo_turma      | VARCHAR(20)  | PK (composta), FK → tb_matriculas                     | Código da turma                                 | Relacionamento com Turma                     |
| pk_avaliacao_numero  | INT          | PK (composta), CHECK (1 a 4)                          | Número da avaliação (1ª, 2ª, 3ª, 4ª)            | Comparação de desempenho entre avaliações     |
| nota                 | DECIMAL(3,2) | CHECK (0 a 10)                                        | Nota obtida pelo aluno                           | Métrica principal de desempenho acadêmico     |
| peso                 | DECIMAL(3,2) | DEFAULT 1.0, CHECK (> 0)                              | Peso da avaliação na média final                | Cálculo de média ponderada                    |
| data_avaliacao       | DATE         | NOT NULL                                              | Data de aplicação da avaliação                   | Correlação temporal com desempenho            |
| data_criacao         | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                             | Data/hora de criação do registro                 | Auditoria                                     |

### Tabela: `tb_faltas`

| Campo             | Tipo      | Restrição                                     | Descrição                                      | Observação (Uso Analítico)                |
|-------------------|-----------|-----------------------------------------------|------------------------------------------------|-------------------------------------------|
| pk_cpf_aluno      | CHAR(11)  | PK (composta), FK → tb_matriculas              | CPF do aluno                                   | Relacionamento com Aluno                  |
| pk_codigo_turma   | VARCHAR(20)| PK (composta), FK → tb_matriculas              | Código da turma                                | Relacionamento com Turma                  |
| pk_data_aula      | DATE      | PK (composta)                                  | Data da aula em que ocorreu falta              | Permite agrupamento temporal              |
| quantidade_faltas | INT       | DEFAULT 1, CHECK (≥ 1)                         | Número de faltas registradas naquela data      | Acumulador para cálculo de frequência     |
| data_registro     | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP                      | Data/hora do registro                          | Auditoria                                 |

### Tabela: `tb_grade_horaria`

| Campo                 | Tipo        | Restrição                                                         | Descrição                                    | Observação (Uso Analítico)           |
|-----------------------|-------------|-------------------------------------------------------------------|----------------------------------------------|--------------------------------------|
| pk_codigo_turma       | VARCHAR(20) | PK (composta), FK → tb_turmas                                      | Código da turma                              | Relacionamento com Turma             |
| pk_codigo_disciplina  | VARCHAR(20) | PK (composta), FK → tb_disciplinas                                 | Código da disciplina                         | Relacionamento com Disciplina        |
| dia_semana            | VARCHAR(10) | NOT NULL, CHECK ('segunda'..'sabado')                              | Dia da semana do encontro                    | Análise de distribuição de carga     |
| hora_inicio           | TIME        | NOT NULL                                                           | Horário de início da aula                    | Conflito de horários                 |
| hora_fim              | TIME        | NOT NULL, CHECK (hora_fim > hora_inicio)                           | Horário de término da aula                   | Cálculo de duração real              |
| sala                  | VARCHAR(20) |                                                                   | Identificação da sala de aula                | Ocupação de espaço físico            |

---

## Módulo Financeiro Educacional

### Tabela: `tb_contratos_educacionais`

| Campo               | Tipo         | Restrição                                                | Descrição                                         | Observação (Uso Analítico)                      |
|---------------------|--------------|----------------------------------------------------------|---------------------------------------------------|-------------------------------------------------|
| pk_numero_contrato  | VARCHAR(20)  | PRIMARY KEY                                              | Número único do contrato                          | Chave natural; identificador de negócio          |
| fk_cpf_aluno        | CHAR(11)     | NOT NULL, FK (composta) → tb_matriculas                   | CPF do aluno                                      | Ligação com dimensão Aluno                      |
| fk_codigo_turma     | VARCHAR(20)  | NOT NULL, FK (composta) → tb_matriculas                   | Código da turma                                   | Ligação com dimensão Turma                      |
| data_assinatura     | DATE         | NOT NULL                                                 | Data de assinatura do contrato                    | Início do vínculo financeiro                    |
| data_validade       | DATE         |                                                          | Data de expiração do contrato                     | Controle de vigência                            |
| valor_total         | DECIMAL(10,2)| NOT NULL, CHECK (> 0)                                    | Valor total do contrato                           | Base para cálculo de receita                    |
| numero_parcelas     | INT          | NOT NULL, CHECK (> 0)                                    | Quantidade de parcelas acordada                   | Análise de perfil de parcelamento               |
| status              | VARCHAR(15)  | DEFAULT 'ativo', CHECK ('ativo','cancelado','concluido') | Situação do contrato                              | Indicador de contratos ativos vs. cancelados    |
| data_criacao        | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                                | Data/hora de criação                              | Auditoria                                       |
| ultima_atualizacao  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE                     | Data/hora da última alteração                     | Auditoria                                       |

### Tabela: `tb_mensalidades`

| Campo               | Tipo         | Restrição                            | Descrição                              | Observação (Uso Analítico)             |
|---------------------|--------------|--------------------------------------|----------------------------------------|----------------------------------------|
| pk_numero_contrato  | VARCHAR(20)  | PK (composta), FK → contratos        | Número do contrato                     | Relacionamento com Contrato            |
| pk_parcela_numero   | INT          | PK (composta), CHECK (≥ 1)           | Número sequencial da parcela           | Ordem cronológica                      |
| data_vencimento     | DATE         | NOT NULL                             | Data de vencimento da parcela          | Base para previsão de inadimplência    |
| valor_parcela       | DECIMAL(10,2)| NOT NULL, CHECK (> 0)                | Valor nominal da parcela               | Métrica financeira                     |
| data_criacao        | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP            | Data/hora de criação                   | Auditoria                              |
| ultima_atualizacao  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE  | Data/hora da última alteração          | Auditoria                              |

### Tabela: `tb_contas_receber`

| Campo                    | Tipo         | Restrição                                            | Descrição                                    | Observação (Uso Analítico)                |
|--------------------------|--------------|------------------------------------------------------|----------------------------------------------|-------------------------------------------|
| pk_fk_numero_contrato    | VARCHAR(20)  | PK (composta), FK → mensalidades                     | Número do contrato                           | Relacionamento com Contrato               |
| pk_fk_parcela_numero     | INT          | PK (composta), FK → mensalidades                     | Número da parcela                            | Relacionamento com Mensalidade            |
| data_vencimento_original | DATE         | NOT NULL                                             | Data de vencimento original da parcela       | Base de comparação com pagamentos         |
| valor_original           | DECIMAL(10,2)| NOT NULL, CHECK (> 0)                                | Valor original da parcela                    | Valor de referência                       |
| saldo_devedor            | DECIMAL(10,2)| NOT NULL, CHECK (≥ 0)                                | Saldo devedor atualizado                     | Indicador de contas em aberto             |
| status                   | VARCHAR(15)  | DEFAULT 'aberto', CHECK ('aberto','pago','parcial','cancelado') | Status da conta a receber         | Análise de ciclo de recebimento           |
| data_criacao             | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                            | Data/hora de criação                         | Auditoria                                 |
| ultima_atualizacao       | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE                  | Data/hora da última alteração                | Auditoria                                 |

### Tabela: `tb_pagamentos`

| Campo                    | Tipo         | Restrição                                    | Descrição                                      | Observação (Uso Analítico)                 |
|--------------------------|--------------|----------------------------------------------|------------------------------------------------|--------------------------------------------|
| pk_fk_numero_contrato    | VARCHAR(20)  | PK (composta), FK → contas_receber            | Número do contrato                             | Relacionamento com Conta a Receber         |
| pk_fk_parcela_numero     | INT          | PK (composta), FK → contas_receber            | Número da parcela                              | Relacionamento com Parcela                 |
| pk_data_pagamento        | DATE         | PK (composta)                                 | Data em que o pagamento foi efetuado           | Dimensão Tempo na fato                     |
| valor_pago               | DECIMAL(10,2)| NOT NULL, CHECK (> 0)                         | Valor pago                                     | **Métrica principal da fato pagamentos**   |
| forma_pagamento          | VARCHAR(20)  | NOT NULL                                      | Meio utilizado (boleto, cartão, PIX)           | Análise por canal de pagamento             |
| comprovante              | VARCHAR(50)  |                                               | Código ou identificador do comprovante         | Rastreabilidade                            |
| data_registro            | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                    | Data/hora do registro no sistema               | Auditoria                                  |

### Tabela: `tb_inadimplencia`

| Campo                      | Tipo         | Restrição                                         | Descrição                                    | Observação (Uso Analítico)                    |
|----------------------------|--------------|---------------------------------------------------|----------------------------------------------|-----------------------------------------------|
| pk_fk_numero_contrato      | VARCHAR(20)  | PK (composta), FK → contas_receber                 | Número do contrato                           | Relacionamento com Conta a Receber            |
| pk_fk_parcela_numero       | INT          | PK (composta), FK → contas_receber                 | Número da parcela                            | Relacionamento com Parcela                    |
| data_inicio_inadimplencia  | DATE         | NOT NULL                                          | Data em que a parcela entrou em atraso       | Início do período de inadimplência            |
| data_regularizacao         | DATE         |                                                   | Data de regularização (se houver)            | Análise de tempo para regularização           |
| dias_atraso                | INT          |                                                   | Número acumulado de dias de atraso           | **Indicador crítico de inadimplência**        |
| juros_acumulados           | DECIMAL(10,2)| DEFAULT 0                                         | Juros acumulados até o momento               | Análise de impacto financeiro                 |
| status                     | VARCHAR(15)  | DEFAULT 'pendente', CHECK ('pendente','regularizada') | Situação da inadimplência                 | Filtro para ações de cobrança                 |
| data_criacao               | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                         | Data/hora de criação                         | Auditoria                                     |
| ultima_atualizacao         | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE               | Data/hora da última alteração                | Auditoria                                     |

### Tabela: `tb_contas_pagar`

| Campo                   | Tipo         | Restrição                                            | Descrição                                          | Observação (Uso Analítico)                |
|-------------------------|--------------|------------------------------------------------------|----------------------------------------------------|-------------------------------------------|
| pk_fk_cpf_funcionario   | CHAR(11)     | PK (composta), FK → tb_funcionarios                  | CPF do funcionário (beneficiário)                  | Ligação com RH                            |
| pk_competencia          | CHAR(6)      | PK (composta), NOT NULL, formato AAAAMM              | Mês/ano de competência da despesa                  | Dimensão temporal                         |
| pk_tipo_despesa         | VARCHAR(30)  | PK (composta), NOT NULL                              | Tipo de despesa (salário, fornecedor, etc.)        | Classificação contábil                    |
| valor                   | DECIMAL(10,2)| NOT NULL, CHECK (> 0)                                | Valor da despesa                                   | Métrica de saídas financeiras             |
| data_vencimento         | DATE         | NOT NULL                                             | Data de vencimento                                 | Base para fluxo de caixa                  |
| data_pagamento          | DATE         |                                                      | Data em que o pagamento foi realizado              | Indicador de pontualidade                 |
| status                  | VARCHAR(15)  | DEFAULT 'pendente', CHECK ('pendente','pago','cancelado') | Situação da conta a pagar                    | Controle de obrigações                    |
| data_criacao            | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                            | Data/hora de criação                               | Auditoria                                 |
| ultima_atualizacao      | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE                  | Data/hora da última alteração                      | Auditoria                                 |

---

## Módulo de Recursos Humanos

### Tabela: `tb_funcionarios`

| Campo              | Tipo        | Restrição                            | Descrição                                | Observação (Uso Analítico)               |
|--------------------|-------------|--------------------------------------|------------------------------------------|------------------------------------------|
| pk_cpf             | CHAR(11)    | PRIMARY KEY, CHECK (11 dígitos)      | CPF do funcionário (apenas números)      | Chave natural; dimensão Funcionário      |
| nome               | VARCHAR(100)| NOT NULL                             | Nome completo                            | Atributo descritivo                     |
| email              | VARCHAR(100)| NOT NULL, UNIQUE, CHECK (formato)    | E‑mail único                             | Comunicação                             |
| data_nascimento    | DATE        | NOT NULL, CHECK (≤ data atual)       | Data de nascimento                       | Cálculo de faixa etária                 |
| data_admissao      | DATE        | NOT NULL                             | Data de admissão na instituição          | Tempo de casa; rotatividade             |
| cargo              | VARCHAR(50) | NOT NULL                             | Cargo/função exercida                    | Segmentação por função                  |
| data_demissao      | DATE        |                                      | Data de desligamento                     | Indicador de turnover                   |
| data_criacao       | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP            | Data/hora de criação                     | Auditoria                               |
| ultima_atualizacao | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP ON UPDATE  | Data/hora da última alteração            | Auditoria                               |

### Tabela: `tb_contatos_funcionario`

| Campo               | Tipo        | Restrição                                   | Descrição                         | Observação             |
|---------------------|-------------|---------------------------------------------|-----------------------------------|------------------------|
| pk_cpf_funcionario  | CHAR(11)    | PK (composta), FK → tb_funcionarios         | CPF do funcionário                | Ligação com funcionário|
| pk_telefone         | VARCHAR(15) | PK (composta), CHECK (10 ou 11 dígitos)     | Número de telefone                | Meio de contato        |
| tipo_contato        | VARCHAR(15) | NOT NULL, CHECK ('celular','residencial','comercial') | Tipo de telefone         | Canal de comunicação   |

### Tabela: `tb_professores`

| Campo         | Tipo        | Restrição                            | Descrição                                  | Observação (Uso Analítico)          |
|---------------|-------------|--------------------------------------|--------------------------------------------|-------------------------------------|
| pk_cpf        | CHAR(11)    | PRIMARY KEY, FK → tb_funcionarios    | CPF do professor                           | Especialização de funcionário       |
| titulacao     | VARCHAR(50) |                                      | Titulação acadêmica (Mestre, Doutor…)      | Indicador de qualificação           |
| especialidade | VARCHAR(100)|                                      | Área de especialidade                       | Alocação de disciplinas             |
| registro_mec  | VARCHAR(20) | UNIQUE                               | Número de registro no MEC                  | Conformidade legal                  |
| data_criacao  | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP            | Data/hora de criação                        | Auditoria                           |

### Tabela: `tb_vinculos_professor_disciplina`

| Campo                 | Tipo        | Restrição                                          | Descrição                                    | Observação (Uso Analítico)               |
|-----------------------|-------------|----------------------------------------------------|----------------------------------------------|------------------------------------------|
| pk_cpf_professor      | CHAR(11)    | PK (composta), FK → tb_professores                 | CPF do professor                             | Relacionamento com Professor             |
| pk_codigo_disciplina  | VARCHAR(20) | PK (composta), FK → tb_disciplinas                 | Código da disciplina                         | Relacionamento com Disciplina            |
| pk_codigo_turma       | VARCHAR(20) | PK (composta), FK → tb_turmas                      | Código da turma                              | Relacionamento com Turma                 |
| data_inicio           | DATE        | NOT NULL                                           | Data de início da alocação                   | Histórico de alocação                    |
| data_fim              | DATE        |                                                    | Data de fim (se encerrada)                   | Indicador de alocação ativa              |

### Tabela: `tb_carga_horaria_docente`

| Campo               | Tipo         | Restrição                                   | Descrição                                      | Observação (Uso Analítico)              |
|---------------------|--------------|---------------------------------------------|------------------------------------------------|-----------------------------------------|
| pk_cpf_professor    | CHAR(11)     | PK (composta), FK → tb_professores           | CPF do professor                               | Relacionamento com Professor            |
| pk_ano_semestre     | CHAR(6)      | PK (composta), formato AAAAMM                | Semestre/ano de referência                     | Dimensão temporal                       |
| carga_horaria_total | DECIMAL(5,2) | NOT NULL, CHECK (≥ 0)                        | Total de horas contratadas no semestre         | Teto para alocação; análise de custo    |
| data_criacao        | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                    | Data/hora de criação                           | Auditoria                               |
| ultima_atualizacao  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE          | Data/hora da última alteração                  | Auditoria                               |

---

## Módulo Analítico (Star Schema)

### Tabela: `dim_tempo`

| Campo         | Tipo       | Restrição                 | Descrição                                 | Observação (Uso Analítico)            |
|---------------|------------|---------------------------|-------------------------------------------|---------------------------------------|
| sk_tempo      | INT        | PRIMARY KEY, AUTO_INCREMENT | Surrogate key da dimensão tempo          | Junção com fato                       |
| data_completa | DATE       | NOT NULL, UNIQUE          | Data completa (AAAA-MM-DD)                | Atributo de junção com o OLTP         |
| ano           | SMALLINT   | NOT NULL                  | Ano                                       | Agregação temporal                    |
| mes           | TINYINT    | NOT NULL                  | Número do mês (1‑12)                      | Sazonalidade                          |
| nome_mes      | VARCHAR(10)| NOT NULL                  | Nome do mês em português                  | Relatórios legíveis                   |
| trimestre     | TINYINT    | NOT NULL                  | Trimestre do ano (1‑4)                    | Análise trimestral                    |
| dia_semana    | VARCHAR(10)| NOT NULL                  | Dia da semana (segunda‑domingo)           | Análise por dia útil vs. fim de semana|
| fim_semana    | TINYINT(1) | NOT NULL                  | Indicador (1 = sábado/domingo, 0 = útil)  | Filtro rápido para dias não úteis     |

### Tabela: `dim_aluno`

| Campo          | Tipo        | Restrição                | Descrição                                  | Observação (Uso Analítico)           |
|----------------|-------------|--------------------------|--------------------------------------------|--------------------------------------|
| sk_aluno       | INT         | PRIMARY KEY, AUTO_INCREMENT | Surrogate key da dimensão aluno          | Junção com fato                      |
| cpf            | CHAR(11)    | NOT NULL, UNIQUE         | CPF original (chave natural)               | Rastreamento com origem              |
| nome           | VARCHAR(100)| NOT NULL                 | Nome completo                              | Relatórios                           |
| data_nascimento| DATE        | NOT NULL                 | Data de nascimento                         | Cálculo de idade no momento da análise|
| faixa_etaria   | VARCHAR(20) |                          | Faixa etária (Jovem, Adulto, Sênior)       | Agrupamento demográfico              |
| data_carga     | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP| Data de carga no DW                        | Auditoria do ETL                     |

### Tabela: `dim_curso`

| Campo               | Tipo         | Restrição                | Descrição                         | Observação (Uso Analítico)        |
|---------------------|--------------|--------------------------|-----------------------------------|-----------------------------------|
| sk_curso            | INT          | PRIMARY KEY, AUTO_INCREMENT | Surrogate key da dimensão curso | Junção com fato                   |
| codigo_curso        | VARCHAR(20)  | NOT NULL, UNIQUE         | Código original do curso          | Rastreamento com origem           |
| nome_curso          | VARCHAR(100) | NOT NULL                 | Nome do curso                     | Relatórios                        |
| carga_horaria_total | DECIMAL(6,2) | NOT NULL                 | Carga horária total do curso      | Indicador de densidade curricular |
| duracao_semestres   | INT          | NOT NULL                 | Duração do curso em semestres     | Tempo médio de conclusão          |
| data_carga          | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP| Data de carga no DW               | Auditoria do ETL                  |

### Tabela: `dim_turma`

| Campo         | Tipo        | Restrição                | Descrição                                  | Observação (Uso Analítico)        |
|---------------|-------------|--------------------------|--------------------------------------------|-----------------------------------|
| sk_turma      | INT         | PRIMARY KEY, AUTO_INCREMENT | Surrogate key da dimensão turma          | Junção com fato                   |
| codigo_turma  | VARCHAR(20) | NOT NULL, UNIQUE         | Código original da turma                   | Rastreamento com origem           |
| semestre_ano  | CHAR(6)     | NOT NULL                 | Semestre/ano (AAAAMM)                      | Dimensão temporal interna         |
| periodo       | VARCHAR(15) | NOT NULL                 | Período (matutino, vespertino, noturno)    | Segmentação por turno             |
| data_carga    | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP| Data de carga no DW                        | Auditoria do ETL                  |

### Tabela: `fato_pagamentos`

| Campo        | Tipo         | Restrição                          | Descrição                              | Observação (Uso Analítico)                 |
|--------------|--------------|------------------------------------|----------------------------------------|--------------------------------------------|
| sk_pagamento | INT          | PRIMARY KEY, AUTO_INCREMENT       | Surrogate key da fato                  | Identificador único da linha               |
| fk_tempo     | INT          | NOT NULL, FK → dim_tempo.sk_tempo | Chave estrangeira para dimensão Tempo  | Permite análise temporal do pagamento      |
| fk_aluno     | INT          | NOT NULL, FK → dim_aluno.sk_aluno | Chave estrangeira para dimensão Aluno  | Permite análise por perfil de aluno        |
| fk_curso     | INT          | NOT NULL, FK → dim_curso.sk_curso | Chave estrangeira para dimensão Curso  | Permite análise por curso                  |
| fk_turma     | INT          | NOT NULL, FK → dim_turma.sk_turma | Chave estrangeira para dimensão Turma  | Permite análise por unidade de oferta      |
| valor_pago   | DECIMAL(10,2)| NOT NULL                          | Valor do pagamento                     | **Métrica principal** – soma, média, etc.  |