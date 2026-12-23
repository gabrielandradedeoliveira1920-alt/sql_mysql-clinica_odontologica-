# sql_mysqlclinica_odontologica-
CREATE DATABASE IF NOT EXISTS ClinicaOdontologica
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci;

USE ClinicaOdontologica;

CREATE TABLE endereco (
    id_endereco INT AUTO_INCREMENT PRIMARY KEY,
    cep VARCHAR(9),
    logradouro VARCHAR(180),
    numero VARCHAR(20),
    complemento VARCHAR(80),
    bairro VARCHAR(100),
    cidade VARCHAR(100),
    uf CHAR(2)
) ENGINE=InnoDB;

CREATE TABLE paciente (
    id_paciente INT AUTO_INCREMENT PRIMARY KEY,
    nome_completo VARCHAR(150) NOT NULL,
    cpf VARCHAR(14) UNIQUE,
    data_nascimento DATE,
    tipo_atendimento VARCHAR(30) NOT NULL,
    id_endereco INT,
    observacoes_gerais TEXT,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT ck_paciente_tipo_atendimento
        CHECK (tipo_atendimento IN ('particular', 'convenio', 'misto')),
    CONSTRAINT fk_paciente_endereco FOREIGN KEY (id_endereco)
        REFERENCES endereco (id_endereco),
    INDEX ix_paciente_nome_completo (nome_completo)
) ENGINE=InnoDB;

CREATE TABLE telefone (
    id_telefone INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    numero VARCHAR(20) NOT NULL,
    tipo VARCHAR(20),
    principal BOOLEAN NOT NULL DEFAULT FALSE,
    whatsapp BOOLEAN NOT NULL DEFAULT FALSE,
    CONSTRAINT uq_telefone_paciente_numero UNIQUE (id_paciente, numero),
    CONSTRAINT ck_telefone_tipo
        CHECK (tipo IS NULL OR tipo IN ('celular', 'fixo', 'comercial')),
    CONSTRAINT fk_telefone_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente)
) ENGINE=InnoDB;

CREATE TABLE responsavel (
    id_responsavel INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    cpf VARCHAR(14) UNIQUE,
    telefone VARCHAR(20),
    parentesco VARCHAR(50)
) ENGINE=InnoDB;

CREATE TABLE paciente_responsavel (
    id_paciente_responsavel INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_responsavel INT NOT NULL,
    responsavel_legal BOOLEAN NOT NULL DEFAULT FALSE,
    CONSTRAINT uq_paciente_responsavel_par UNIQUE (id_paciente, id_responsavel),
    CONSTRAINT fk_paciente_responsavel_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_paciente_responsavel_responsavel FOREIGN KEY (id_responsavel)
        REFERENCES responsavel (id_responsavel)
) ENGINE=InnoDB;

CREATE TABLE convenio (
    id_convenio INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(120) NOT NULL,
    cnpj VARCHAR(18) UNIQUE,
    telefone VARCHAR(20),
    ativo BOOLEAN NOT NULL DEFAULT TRUE
) ENGINE=InnoDB;

CREATE TABLE plano_convenio (
    id_plano_convenio INT AUTO_INCREMENT PRIMARY KEY,
    id_convenio INT NOT NULL,
    nome_plano VARCHAR(120) NOT NULL,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT uq_plano_convenio_nome UNIQUE (id_convenio, nome_plano),
    CONSTRAINT fk_plano_convenio_convenio FOREIGN KEY (id_convenio)
        REFERENCES convenio (id_convenio)
) ENGINE=InnoDB;

CREATE TABLE paciente_convenio (
    id_paciente_convenio INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_plano_convenio INT NOT NULL,
    numero_carterinha VARCHAR(60) NOT NULL,
    validade DATE,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT uq_paciente_convenio_carteirinha UNIQUE (id_plano_convenio, numero_carterinha),
    CONSTRAINT fk_paciente_convenio_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_paciente_convenio_plano FOREIGN KEY (id_plano_convenio)
        REFERENCES plano_convenio (id_plano_convenio)
) ENGINE=InnoDB;

CREATE TABLE indicacao_paciente (
    id_indicacao INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_indicador INT,
    nome_indicador_externo VARCHAR(150),
    data_indicacao DATE NOT NULL,
    CONSTRAINT ck_indicacao_origem
        CHECK (id_indicador IS NOT NULL OR nome_indicador_externo IS NOT NULL),
    CONSTRAINT fk_indicacao_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_indicacao_indicador FOREIGN KEY (id_indicador)
        REFERENCES paciente (id_paciente)
) ENGINE=InnoDB;

CREATE TABLE preferencia_paciente (
    id_preferencia INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    descricao VARCHAR(255),
    horario_preferido VARCHAR(100),
    atualizado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_preferencia_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente)
) ENGINE=InnoDB;

CREATE TABLE funcionario (
    id_funcionario INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    cpf VARCHAR(14) UNIQUE,
    cargo VARCHAR(80) NOT NULL,
    email VARCHAR(150) UNIQUE,
    ativo BOOLEAN NOT NULL DEFAULT TRUE
) ENGINE=InnoDB;

CREATE TABLE dentista (
    id_dentista INT AUTO_INCREMENT PRIMARY KEY,
    id_funcionario INT NOT NULL UNIQUE,
    cro VARCHAR(20) NOT NULL,
    uf_cro CHAR(2) NOT NULL,
    CONSTRAINT uq_dentista_cro_uf UNIQUE (cro, uf_cro),
    CONSTRAINT fk_dentista_funcionario FOREIGN KEY (id_funcionario)
        REFERENCES funcionario (id_funcionario)
) ENGINE=InnoDB;

CREATE TABLE especialidade (
    id_especialidade INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE dentista_especialidade (
    id_dentista_especialidade INT AUTO_INCREMENT PRIMARY KEY,
    id_dentista INT NOT NULL,
    id_especialidade INT NOT NULL,
    CONSTRAINT uq_dentista_especialidade_par UNIQUE (id_dentista, id_especialidade),
    CONSTRAINT fk_dentista_esp_dentista FOREIGN KEY (id_dentista)
        REFERENCES dentista (id_dentista),
    CONSTRAINT fk_dentista_esp_especialidade FOREIGN KEY (id_especialidade)
        REFERENCES especialidade (id_especialidade)
) ENGINE=InnoDB;

CREATE TABLE sala (
    id_sala INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(80) NOT NULL UNIQUE,
    ativa BOOLEAN NOT NULL DEFAULT TRUE
) ENGINE=InnoDB;

CREATE TABLE horario_profissional (
    id_horario INT AUTO_INCREMENT PRIMARY KEY,
    id_dentista INT NOT NULL,
    dia_semana TINYINT NOT NULL,
    inicio TIME NOT NULL,
    fim TIME NOT NULL,
    CONSTRAINT ck_horario_dia_semana CHECK (dia_semana BETWEEN 0 AND 6),
    CONSTRAINT ck_horario_intervalo CHECK (fim > inicio),
    CONSTRAINT fk_horario_profissional_dentista FOREIGN KEY (id_dentista)
        REFERENCES dentista (id_dentista)
) ENGINE=InnoDB;

CREATE TABLE bloqueio_agenda (
    id_bloqueio INT AUTO_INCREMENT PRIMARY KEY,
    id_dentista INT,
    id_sala INT,
    inicio DATETIME NOT NULL,
    fim DATETIME NOT NULL,
    motivo VARCHAR(200),
    CONSTRAINT ck_bloqueio_intervalo CHECK (fim > inicio),
    CONSTRAINT ck_bloqueio_alvo CHECK (id_dentista IS NOT NULL OR id_sala IS NOT NULL),
    CONSTRAINT fk_bloqueio_dentista FOREIGN KEY (id_dentista)
        REFERENCES dentista (id_dentista),
    CONSTRAINT fk_bloqueio_sala FOREIGN KEY (id_sala)
        REFERENCES sala (id_sala)
) ENGINE=InnoDB;

CREATE TABLE status_agendamento (
    id_status_agendamento INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE agendamento (
    id_agendamento INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_dentista INT NOT NULL,
    id_sala INT,
    id_status_agendamento INT NOT NULL,
    inicio DATETIME NOT NULL,
    fim DATETIME NOT NULL,
    canal VARCHAR(40),
    criado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT ck_agendamento_intervalo CHECK (fim > inicio),
    CONSTRAINT fk_agendamento_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_agendamento_dentista FOREIGN KEY (id_dentista)
        REFERENCES dentista (id_dentista),
    CONSTRAINT fk_agendamento_sala FOREIGN KEY (id_sala)
        REFERENCES sala (id_sala),
    CONSTRAINT fk_agendamento_status FOREIGN KEY (id_status_agendamento)
        REFERENCES status_agendamento (id_status_agendamento),
    INDEX ix_agendamento_dentista_inicio (id_dentista, inicio),
    INDEX ix_agendamento_sala_inicio (id_sala, inicio)
) ENGINE=InnoDB;

CREATE TABLE tipo_procedimento (
    id_tipo_procedimento INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(150) NOT NULL UNIQUE,
    duracao_minutos INT NOT NULL,
    valor_referencia DECIMAL(12,2),
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT ck_tipo_procedimento_duracao CHECK (duracao_minutos > 0),
    CONSTRAINT ck_tipo_procedimento_valor CHECK (valor_referencia IS NULL OR valor_referencia >= 0)
) ENGINE=InnoDB;

CREATE TABLE agendamento_procedimento (
    id_agendamento_procedimento INT AUTO_INCREMENT PRIMARY KEY,
    id_agendamento INT NOT NULL,
    id_tipo_procedimento INT NOT NULL,
    duracao_prevista_min INT NOT NULL,
    CONSTRAINT uq_agendamento_procedimento_par UNIQUE (id_agendamento, id_tipo_procedimento),
    CONSTRAINT ck_ag_proc_duracao CHECK (duracao_prevista_min > 0),
    CONSTRAINT fk_ag_proc_agendamento FOREIGN KEY (id_agendamento)
        REFERENCES agendamento (id_agendamento),
    CONSTRAINT fk_ag_proc_tipo FOREIGN KEY (id_tipo_procedimento)
        REFERENCES tipo_procedimento (id_tipo_procedimento)
) ENGINE=InnoDB;

CREATE TABLE remarcacao (
    id_remarcacao INT AUTO_INCREMENT PRIMARY KEY,
    id_agendamento INT NOT NULL,
    fim_anterior DATETIME NOT NULL,
    inicio_novo DATETIME NOT NULL,
    fim_novo DATETIME NOT NULL,
    motivo VARCHAR(255),
    registrado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id_funcionario INT,
    CONSTRAINT ck_remarcacao_intervalo CHECK (fim_novo > inicio_novo),
    CONSTRAINT fk_remarcacao_agendamento FOREIGN KEY (id_agendamento)
        REFERENCES agendamento (id_agendamento),
    CONSTRAINT fk_remarcacao_funcionario FOREIGN KEY (id_funcionario)
        REFERENCES funcionario (id_funcionario)
) ENGINE=InnoDB;

CREATE TABLE cancelamento (
    id_cancelamento INT AUTO_INCREMENT PRIMARY KEY,
    id_agendamento INT NOT NULL UNIQUE,
    motivo VARCHAR(255),
    solicitado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    antecedencia_minutos INT,
    id_funcionario INT,
    CONSTRAINT fk_cancelamento_agendamento FOREIGN KEY (id_agendamento)
        REFERENCES agendamento (id_agendamento),
    CONSTRAINT fk_cancelamento_funcionario FOREIGN KEY (id_funcionario)
        REFERENCES funcionario (id_funcionario)
) ENGINE=InnoDB;

CREATE TABLE falta_paciente (
    id_falta CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    id_agendamento INT NOT NULL UNIQUE,
    data_registro DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    justificativa VARCHAR(255),
    id_funcionario INT,
    CONSTRAINT fk_falta_agendamento FOREIGN KEY (id_agendamento)
        REFERENCES agendamento (id_agendamento),
    CONSTRAINT fk_falta_funcionario FOREIGN KEY (id_funcionario)
        REFERENCES funcionario (id_funcionario)
) ENGINE=InnoDB;

CREATE TABLE anamnese (
    id_anamnese INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    data_registro DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    gestante BOOLEAN NOT NULL DEFAULT FALSE,
    observacoes TEXT,
    id_funcionario INT,
    CONSTRAINT fk_anamnese_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_anamnese_funcionario FOREIGN KEY (id_funcionario)
        REFERENCES funcionario (id_funcionario)
) ENGINE=InnoDB;

CREATE TABLE alergia (
    id_alergia INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(120) NOT NULL UNIQUE,
    descricao TEXT
) ENGINE=InnoDB;

CREATE TABLE paciente_alergia (
    id_paciente_alergia INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_alergia INT NOT NULL,
    gravidade VARCHAR(30),
    observacoes TEXT,
    CONSTRAINT uq_paciente_alergia_par UNIQUE (id_paciente, id_alergia),
    CONSTRAINT fk_pac_alergia_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_pac_alergia_alergia FOREIGN KEY (id_alergia)
        REFERENCES alergia (id_alergia)
) ENGINE=InnoDB;

CREATE TABLE doenca (
    id_doenca INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(120) NOT NULL UNIQUE,
    descricao TEXT
) ENGINE=InnoDB;

CREATE TABLE paciente_doenca (
    id_paciente_doenca INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_doenca INT NOT NULL,
    observacoes TEXT,
    ativa BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT uq_paciente_doenca_par UNIQUE (id_paciente, id_doenca),
    CONSTRAINT fk_pac_doenca_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_pac_doenca_doenca FOREIGN KEY (id_doenca)
        REFERENCES doenca (id_doenca)
) ENGINE=InnoDB;

CREATE TABLE medicamento (
    id_medicamento INT AUTO_INCREMENT PRIMARY KEY,
    nome_descricao VARCHAR(180) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE paciente_medicamento (
    id_paciente_medicamento INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_medicamento INT NOT NULL,
    dose VARCHAR(60),
    frequencia VARCHAR(60),
    uso_continuo BOOLEAN NOT NULL DEFAULT FALSE,
    CONSTRAINT fk_pac_med_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_pac_med_medicamento FOREIGN KEY (id_medicamento)
        REFERENCES medicamento (id_medicamento)
) ENGINE=InnoDB;

CREATE TABLE condicao_clinica (
    id_condicao INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    tipo VARCHAR(60),
    descricao TEXT,
    data_registro DATE NOT NULL,
    ativa BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT fk_condicao_clinica_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente)
) ENGINE=InnoDB;

CREATE TABLE alerta_clinico (
    id_alerta INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    descricao VARCHAR(255) NOT NULL,
    nivel VARCHAR(30),
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT ck_alerta_nivel
        CHECK (nivel IS NULL OR nivel IN ('baixo', 'medio', 'alto', 'critico')),
    CONSTRAINT fk_alerta_clinico_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente)
) ENGINE=InnoDB;

CREATE TABLE prontuario (
    id_prontuario INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL UNIQUE,
    data_abertura DATE NOT NULL,
    observacoes TEXT,
    CONSTRAINT fk_prontuario_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente)
) ENGINE=InnoDB;

CREATE TABLE atendimento (
    id_atendimento INT AUTO_INCREMENT PRIMARY KEY,
    id_agendamento INT UNIQUE,
    id_prontuario INT NOT NULL,
    id_dentista INT NOT NULL,
    inicio_real DATETIME,
    fim_real DATETIME,
    observacoes TEXT,
    CONSTRAINT ck_atendimento_intervalo
        CHECK (fim_real IS NULL OR inicio_real IS NULL OR fim_real >= inicio_real),
    CONSTRAINT fk_atendimento_agendamento FOREIGN KEY (id_agendamento)
        REFERENCES agendamento (id_agendamento),
    CONSTRAINT fk_atendimento_prontuario FOREIGN KEY (id_prontuario)
        REFERENCES prontuario (id_prontuario),
    CONSTRAINT fk_atendimento_dentista FOREIGN KEY (id_dentista)
        REFERENCES dentista (id_dentista)
) ENGINE=InnoDB;

CREATE TABLE evolucao_clinica (
    id_evolucao INT AUTO_INCREMENT PRIMARY KEY,
    id_atendimento INT NOT NULL,
    descricao TEXT NOT NULL,
    orientacao_retorno TEXT,
    data_registro DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_evolucao_atendimento FOREIGN KEY (id_atendimento)
        REFERENCES atendimento (id_atendimento)
) ENGINE=InnoDB;

CREATE TABLE dente (
    id_dente INT AUTO_INCREMENT PRIMARY KEY,
    codigo_fdi VARCHAR(10) NOT NULL UNIQUE,
    descricao VARCHAR(100)
) ENGINE=InnoDB;

CREATE TABLE regiao_bucal (
    id_regiao INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE plano_tratamento (
    id_plano_tratamento INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_dentista INT NOT NULL,
    criado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(30) NOT NULL,
    observacoes TEXT,
    CONSTRAINT fk_plano_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_plano_dentista FOREIGN KEY (id_dentista)
        REFERENCES dentista (id_dentista)
) ENGINE=InnoDB;

CREATE TABLE item_plano_tratamento (
    id_item_plano INT AUTO_INCREMENT PRIMARY KEY,
    id_plano_tratamento INT NOT NULL,
    id_tipo_procedimento INT NOT NULL,
    id_dente INT,
    id_regiao INT,
    status VARCHAR(30) NOT NULL,
    ordem INT NOT NULL DEFAULT 1,
    CONSTRAINT fk_item_plano_plano FOREIGN KEY (id_plano_tratamento)
        REFERENCES plano_tratamento (id_plano_tratamento),
    CONSTRAINT fk_item_plano_tipo FOREIGN KEY (id_tipo_procedimento)
        REFERENCES tipo_procedimento (id_tipo_procedimento),
    CONSTRAINT fk_item_plano_dente FOREIGN KEY (id_dente)
        REFERENCES dente (id_dente),
    CONSTRAINT fk_item_plano_regiao FOREIGN KEY (id_regiao)
        REFERENCES regiao_bucal (id_regiao)
) ENGINE=InnoDB;

CREATE TABLE procedimento_realizado (
    id_procedimento_realizado INT AUTO_INCREMENT PRIMARY KEY,
    id_atendimento INT NOT NULL,
    id_tipo_procedimento INT NOT NULL,
    id_dente INT,
    id_regiao INT,
    id_item_plano INT,
    descricao TEXT,
    realizado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_proc_real_atendimento FOREIGN KEY (id_atendimento)
        REFERENCES atendimento (id_atendimento),
    CONSTRAINT fk_proc_real_tipo FOREIGN KEY (id_tipo_procedimento)
        REFERENCES tipo_procedimento (id_tipo_procedimento),
    CONSTRAINT fk_proc_real_dente FOREIGN KEY (id_dente)
        REFERENCES dente (id_dente),
    CONSTRAINT fk_proc_real_regiao FOREIGN KEY (id_regiao)
        REFERENCES regiao_bucal (id_regiao),
    CONSTRAINT fk_proc_real_item_plano FOREIGN KEY (id_item_plano)
        REFERENCES item_plano_tratamento (id_item_plano)
) ENGINE=InnoDB;

CREATE TABLE material_odontologico (
    id_material INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(150) NOT NULL UNIQUE,
    unidade VARCHAR(20) NOT NULL
) ENGINE=InnoDB;

CREATE TABLE procedimento_material (
    id_procedimento_material INT AUTO_INCREMENT PRIMARY KEY,
    id_procedimento_realizado INT NOT NULL,
    id_material INT NOT NULL,
    quantidade DECIMAL(12,3) NOT NULL,
    observacoes VARCHAR(255),
    CONSTRAINT ck_proc_mat_quantidade CHECK (quantidade > 0),
    CONSTRAINT fk_proc_mat_proc FOREIGN KEY (id_procedimento_realizado)
        REFERENCES procedimento_realizado (id_procedimento_realizado),
    CONSTRAINT fk_proc_mat_material FOREIGN KEY (id_material)
        REFERENCES material_odontologico (id_material)
) ENGINE=InnoDB;

CREATE TABLE exame_radiologico (
    id_exame INT AUTO_INCREMENT PRIMARY KEY,
    id_atendimento INT NOT NULL,
    tipo VARCHAR(80) NOT NULL,
    solicitado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    realizado_em DATETIME,
    resultado TEXT,
    arquivo_url VARCHAR(500),
    CONSTRAINT fk_exame_atendimento FOREIGN KEY (id_atendimento)
        REFERENCES atendimento (id_atendimento)
) ENGINE=InnoDB;

CREATE TABLE condicao_parcelamento (
    id_condicao_parcelamento INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(120) NOT NULL,
    quantidade_parcelas INT NOT NULL,
    entrada_percentual DECIMAL(5,2) NOT NULL DEFAULT 0,
    meio VARCHAR(50),
    CONSTRAINT ck_cond_parc_parcelas CHECK (quantidade_parcelas > 0),
    CONSTRAINT ck_cond_parc_entrada CHECK (entrada_percentual BETWEEN 0 AND 100)
) ENGINE=InnoDB;

CREATE TABLE orcamento (
    id_orcamento INT AUTO_INCREMENT PRIMARY KEY,
    id_plano_tratamento INT NOT NULL,
    criado_em DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    validade DATE,
    status VARCHAR(30) NOT NULL,
    desconto_tipo VARCHAR(20),
    desconto_valor DECIMAL(12,2) NOT NULL DEFAULT 0,
    total DECIMAL(12,2) NOT NULL,
    id_condicao_parcelamento INT,
    CONSTRAINT ck_orcamento_desconto_tipo
        CHECK (desconto_tipo IS NULL OR desconto_tipo IN ('percentual', 'valor')),
    CONSTRAINT ck_orcamento_valores CHECK (desconto_valor >= 0 AND total >= 0),
    CONSTRAINT fk_orcamento_plano FOREIGN KEY (id_plano_tratamento)
        REFERENCES plano_tratamento (id_plano_tratamento),
    CONSTRAINT fk_orcamento_condicao FOREIGN KEY (id_condicao_parcelamento)
        REFERENCES condicao_parcelamento (id_condicao_parcelamento)
) ENGINE=InnoDB;

CREATE TABLE item_orcamento (
    id_item_orcamento INT AUTO_INCREMENT PRIMARY KEY,
    id_orcamento INT NOT NULL,
    id_item_plano INT,
    quantidade INT NOT NULL DEFAULT 1,
    valor_unitario DECIMAL(12,2) NOT NULL,
    subtotal DECIMAL(12,2) NOT NULL,
    CONSTRAINT ck_item_orc_valores
        CHECK (quantidade > 0 AND valor_unitario >= 0 AND subtotal >= 0),
    CONSTRAINT fk_item_orc_orcamento FOREIGN KEY (id_orcamento)
        REFERENCES orcamento (id_orcamento),
    CONSTRAINT fk_item_orc_item_plano FOREIGN KEY (id_item_plano)
        REFERENCES item_plano_tratamento (id_item_plano)
) ENGINE=InnoDB;

CREATE TABLE desconto (
    id_desconto INT AUTO_INCREMENT PRIMARY KEY,
    id_orcamento INT NOT NULL,
    tipo VARCHAR(20) NOT NULL,
    valor DECIMAL(12,2) NOT NULL,
    motivo VARCHAR(255),
    CONSTRAINT ck_desconto_tipo CHECK (tipo IN ('percentual', 'valor')),
    CONSTRAINT ck_desconto_valor CHECK (valor >= 0),
    CONSTRAINT fk_desconto_orcamento FOREIGN KEY (id_orcamento)
        REFERENCES orcamento (id_orcamento)
) ENGINE=InnoDB;

CREATE TABLE aprovacao_orcamento (
    id_aprovacao INT AUTO_INCREMENT PRIMARY KEY,
    id_orcamento INT NOT NULL UNIQUE,
    decisao VARCHAR(30) NOT NULL,
    data_decisao DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    assinatura_url VARCHAR(500),
    observacoes TEXT,
    CONSTRAINT ck_aprovacao_decisao
        CHECK (decisao IN ('aprovado', 'rejeitado', 'pendente')),
    CONSTRAINT fk_aprovacao_orcamento FOREIGN KEY (id_orcamento)
        REFERENCES orcamento (id_orcamento)
) ENGINE=InnoDB;

CREATE TABLE guia_convenio (
    id_guia_convenio INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente_convenio INT NOT NULL,
    numero_guia VARCHAR(60) NOT NULL UNIQUE,
    emissao DATE NOT NULL,
    envio DATE,
    status VARCHAR(30) NOT NULL,
    valor_solicitado DECIMAL(12,2) NOT NULL,
    CONSTRAINT ck_guia_valor CHECK (valor_solicitado >= 0),
    CONSTRAINT fk_guia_paciente_convenio FOREIGN KEY (id_paciente_convenio)
        REFERENCES paciente_convenio (id_paciente_convenio)
) ENGINE=InnoDB;

CREATE TABLE item_guia_convenio (
    id_item_guia INT AUTO_INCREMENT PRIMARY KEY,
    id_guia_convenio INT NOT NULL,
    id_procedimento_realizado INT NOT NULL,
    valor_cobrado DECIMAL(12,2) NOT NULL,
    valor_aprovado DECIMAL(12,2),
    CONSTRAINT ck_item_guia_valores
        CHECK (valor_cobrado >= 0 AND (valor_aprovado IS NULL OR valor_aprovado >= 0)),
    CONSTRAINT fk_item_guia_guia FOREIGN KEY (id_guia_convenio)
        REFERENCES guia_convenio (id_guia_convenio),
    CONSTRAINT fk_item_guia_proc FOREIGN KEY (id_procedimento_realizado)
        REFERENCES procedimento_realizado (id_procedimento_realizado)
) ENGINE=InnoDB;

CREATE TABLE repasse_convenio (
    id_repasse INT AUTO_INCREMENT PRIMARY KEY,
    id_guia_convenio INT NOT NULL,
    recebido_em DATETIME NOT NULL,
    valor_recebido DECIMAL(12,2) NOT NULL,
    referencia VARCHAR(100),
    CONSTRAINT ck_repasse_valor CHECK (valor_recebido >= 0),
    CONSTRAINT fk_repasse_guia FOREIGN KEY (id_guia_convenio)
        REFERENCES guia_convenio (id_guia_convenio)
) ENGINE=InnoDB;

CREATE TABLE glosa_convenio (
    id_glosa INT AUTO_INCREMENT PRIMARY KEY,
    id_item_guia INT NOT NULL,
    data_glosa DATE NOT NULL,
    valor_glosado DECIMAL(12,2) NOT NULL,
    motivo VARCHAR(255),
    status VARCHAR(30) NOT NULL,
    CONSTRAINT ck_glosa_valor CHECK (valor_glosado >= 0),
    CONSTRAINT fk_glosa_item_guia FOREIGN KEY (id_item_guia)
        REFERENCES item_guia_convenio (id_item_guia)
) ENGINE=InnoDB;

CREATE TABLE recurso_glosa (
    id_recurso INT AUTO_INCREMENT PRIMARY KEY,
    id_glosa INT NOT NULL,
    protocolado_em DATETIME NOT NULL,
    justificativa TEXT NOT NULL,
    status VARCHAR(30) NOT NULL,
    valor_recuperado DECIMAL(12,2),
    CONSTRAINT ck_recurso_valor CHECK (valor_recuperado IS NULL OR valor_recuperado >= 0),
    CONSTRAINT fk_recurso_glosa FOREIGN KEY (id_glosa)
        REFERENCES glosa_convenio (id_glosa)
) ENGINE=InnoDB;

CREATE TABLE status_pagamento (
    id_status_pagamento INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(40) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE forma_pagamento (
    id_forma_pagamento INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(60) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE conta_receber (
    id_conta_receber INT AUTO_INCREMENT PRIMARY KEY,
    id_paciente INT NOT NULL,
    id_orcamento INT,
    id_guia_convenio INT,
    origem VARCHAR(30) NOT NULL,
    valor_total DECIMAL(12,2) NOT NULL,
    emissao DATE NOT NULL,
    status VARCHAR(30) NOT NULL,
    CONSTRAINT ck_conta_receber_origem CHECK (origem IN ('particular', 'convenio')),
    CONSTRAINT ck_conta_receber_valor CHECK (valor_total >= 0),
    CONSTRAINT ck_conta_receber_vinculo
        CHECK (id_orcamento IS NOT NULL OR id_guia_convenio IS NOT NULL),
    CONSTRAINT fk_conta_receber_paciente FOREIGN KEY (id_paciente)
        REFERENCES paciente (id_paciente),
    CONSTRAINT fk_conta_receber_orcamento FOREIGN KEY (id_orcamento)
        REFERENCES orcamento (id_orcamento),
    CONSTRAINT fk_conta_receber_guia FOREIGN KEY (id_guia_convenio)
        REFERENCES guia_convenio (id_guia_convenio)
) ENGINE=InnoDB;

CREATE TABLE parcela (
    id_parcela INT AUTO_INCREMENT PRIMARY KEY,
    id_conta_receber INT NOT NULL,
    numero INT NOT NULL,
    vencimento DATE NOT NULL,
    valor DECIMAL(12,2) NOT NULL,
    id_status_pagamento INT NOT NULL,
    CONSTRAINT uq_parcela_conta_numero UNIQUE (id_conta_receber, numero),
    CONSTRAINT ck_parcela_numero CHECK (numero > 0),
    CONSTRAINT ck_parcela_valor CHECK (valor >= 0),
    CONSTRAINT fk_parcela_conta FOREIGN KEY (id_conta_receber)
        REFERENCES conta_receber (id_conta_receber),
    CONSTRAINT fk_parcela_status FOREIGN KEY (id_status_pagamento)
        REFERENCES status_pagamento (id_status_pagamento)
) ENGINE=InnoDB;

CREATE TABLE pagamento (
    id_pagamento INT AUTO_INCREMENT PRIMARY KEY,
    id_parcela INT NOT NULL,
    id_forma_pagamento INT NOT NULL,
    pago_em DATETIME NOT NULL,
    valor_pago DECIMAL(12,2) NOT NULL,
    referencia VARCHAR(100),
    CONSTRAINT ck_pagamento_valor CHECK (valor_pago > 0),
    CONSTRAINT fk_pagamento_parcela FOREIGN KEY (id_parcela)
        REFERENCES parcela (id_parcela),
    CONSTRAINT fk_pagamento_forma FOREIGN KEY (id_forma_pagamento)
        REFERENCES forma_pagamento (id_forma_pagamento)
) ENGINE=InnoDB;

CREATE TABLE movimentacao_financeira (
    id_movimentacao INT AUTO_INCREMENT PRIMARY KEY,
    id_pagamento INT,
    id_repasse INT,
    data_movimento DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    tipo VARCHAR(20) NOT NULL,
    valor DECIMAL(12,2) NOT NULL,
    descricao VARCHAR(255),
    CONSTRAINT ck_mov_tipo CHECK (tipo IN ('entrada', 'saida', 'estorno')),
    CONSTRAINT ck_mov_valor CHECK (valor > 0),
    CONSTRAINT ck_mov_origem
        CHECK (tipo = 'saida' OR id_pagamento IS NOT NULL OR id_repasse IS NOT NULL),
    CONSTRAINT fk_mov_pagamento FOREIGN KEY (id_pagamento)
        REFERENCES pagamento (id_pagamento),
    CONSTRAINT fk_mov_repasse FOREIGN KEY (id_repasse)
        REFERENCES repasse_convenio (id_repasse)
) ENGINE=InnoDB;

INSERT INTO status_agendamento (nome) VALUES
('agendado'), ('confirmado'), ('em_atendimento'), ('concluido'), ('cancelado');

INSERT INTO status_pagamento (nome) VALUES
('pendente'), ('pago'), ('parcial'), ('cancelado');

INSERT INTO forma_pagamento (nome) VALUES
('pix'), ('dinheiro'), ('cartao_credito'), ('cartao_debito'), ('boleto'), ('transferencia');

INSERT INTO especialidade (nome) VALUES
('Clinica Geral'), ('Ortodontia'), ('Endodontia'), ('Implantodontia'), ('Periodontia'), ('Odontopediatria');

INSERT INTO sala (nome, ativa) VALUES
('Consultorio 01', TRUE), ('Consultorio 02', TRUE), ('Raio-X Digital', TRUE), ('Cirurgia', TRUE);

INSERT INTO dente (codigo_fdi, descricao) VALUES
('11', 'Incisivo central superior direito'),
('16', 'Primeiro molar superior direito'),
('21', 'Incisivo central superior esquerdo'),
('26', 'Primeiro molar superior esquerdo'),
('36', 'Primeiro molar inferior esquerdo'),
('46', 'Primeiro molar inferior direito'),
('55', 'Segundo molar deciduo superior direito'),
('75', 'Segundo molar deciduo inferior esquerdo');

INSERT INTO regiao_bucal (nome) VALUES
('Arcada Superior'), ('Arcada Inferior'), ('Boca Toda'), ('Quadrante 1');

INSERT INTO alergia (nome, descricao) VALUES
('Dipirona', 'Reacao cutanea moderada'),
('Penicilina', 'Risco de anafilaxia'),
('Latex', 'Dermatite de contato'),
('Iodo', 'Contraste radiologico'),
('Lidocaine', 'Hipersensibilidade anestesica');

INSERT INTO doenca (nome, descricao) VALUES
('Hipertensao Arterial', 'Controle medicamentoso continuo'),
('Diabetes Mellitus Tipo 2', 'Monitorar glicemia antes de cirurgia'),
('Asma', 'Uso de broncodilatador'),
('Gastrite', 'Evitar anti-inflamatorios prolongados');

INSERT INTO medicamento (nome_descricao) VALUES
('Losartana 50mg'), ('Metformina 850mg'), ('Amoxicilina 500mg'), ('Ibuprofeno 600mg');

INSERT INTO material_odontologico (nome, unidade) VALUES
('Resina Composta A2', 'tubo'),
('Anestesico Articana 4%', 'tubete'),
('Luva Nitrila M', 'caixa'),
('Cone Guta-Percha', 'caixa'),
('Fio Sutura Nylon 4-0', 'envelope'),
('Pasta Profilatica', 'bisnaga');

INSERT INTO tipo_procedimento (nome, duracao_minutos, valor_referencia, ativo) VALUES
('Avaliacao Odontologica', 30, 150.00, TRUE),
('Profilaxia e Tartarectomia', 45, 220.00, TRUE),
('Restauracao Resina Simples', 50, 280.00, TRUE),
('Tratamento Endodontico Molar', 90, 950.00, TRUE),
('Implante Osseointegrado', 120, 2400.00, TRUE),
('Manutencao Ortodontica', 30, 190.00, TRUE),
('Exodontia Simples', 40, 320.00, TRUE),
('Clareamento Consultorio', 60, 850.00, TRUE);

INSERT INTO condicao_parcelamento (descricao, quantidade_parcelas, entrada_percentual, meio) VALUES
('A vista PIX', 1, 100.00, 'pix'),
('3x Cartao', 3, 0.00, 'cartao_credito'),
('6x Cartao', 6, 0.00, 'cartao_credito'),
('Entrada 30% + 4x Boleto', 5, 30.00, 'boleto'),
('10x Cartao', 10, 0.00, 'cartao_credito');

INSERT INTO funcionario (nome, cpf, cargo, email, ativo) VALUES
('Dr. Lucas Almeida', '111.111.111-01', 'Dentista', 'lucas.almeida@clinica.com', TRUE),
('Dra. Mariana Costa', '111.111.111-02', 'Dentista', 'mariana.costa@clinica.com', TRUE),
('Dr. Rafael Souza', '111.111.111-03', 'Dentista', 'rafael.souza@clinica.com', TRUE),
('Dra. Beatriz Lima', '111.111.111-04', 'Dentista', 'beatriz.lima@clinica.com', TRUE),
('Camila Ferreira', '111.111.111-05', 'Recepcionista', 'camila.ferreira@clinica.com', TRUE),
('Patricia Rocha', '111.111.111-06', 'ASB', 'patricia.rocha@clinica.com', TRUE),
('Thiago Mendes', '111.111.111-07', 'Financeiro', 'thiago.mendes@clinica.com', TRUE),
('Fernanda Alves', '111.111.111-08', 'Gerente', 'fernanda.alves@clinica.com', TRUE);

INSERT INTO dentista (id_funcionario, cro, uf_cro) VALUES
(1, 'CRO-10001', 'SP'), (2, 'CRO-10002', 'SP'), (3, 'CRO-10003', 'SP'), (4, 'CRO-10004', 'SP');

INSERT INTO dentista_especialidade (id_dentista, id_especialidade) VALUES
(1, 1), (1, 4), (2, 2), (3, 3), (4, 5), (4, 6);

INSERT INTO horario_profissional (id_dentista, dia_semana, inicio, fim) VALUES
(1, 1, '08:00', '18:00'), (1, 3, '08:00', '18:00'),
(2, 2, '09:00', '19:00'), (2, 4, '09:00', '19:00'),
(3, 1, '08:00', '17:00'), (3, 5, '08:00', '17:00'),
(4, 2, '08:00', '18:00'), (4, 6, '08:00', '12:00');

INSERT INTO bloqueio_agenda (id_dentista, id_sala, inicio, fim, motivo) VALUES
(1, NULL, '2026-12-24 12:00:00', '2026-12-24 18:00:00', 'Vespera de Natal'),
(NULL, 3, '2026-12-22 08:00:00', '2026-12-22 10:00:00', 'Calibracao sensor'),
(2, 1, '2026-12-28 14:00:00', '2026-12-28 18:00:00', 'Congresso'),
(3, NULL, '2026-12-31 08:00:00', '2026-12-31 18:00:00', 'Recesso'),
(NULL, 4, '2026-12-29 16:00:00', '2026-12-29 18:00:00', 'Esterilizacao pesada');

INSERT INTO endereco (cep, logradouro, numero, complemento, bairro, cidade, uf) VALUES
('01310-100', 'Av. Paulista', '1000', 'Conj 101', 'Bela Vista', 'Sao Paulo', 'SP'),
('04538-132', 'Av. Brigadeiro Faria Lima', '2200', NULL, 'Jardim Paulistano', 'Sao Paulo', 'SP'),
('05402-000', 'Rua Teodoro Sampaio', '500', 'Apto 42', 'Pinheiros', 'Sao Paulo', 'SP'),
('01414-001', 'Rua Haddock Lobo', '800', NULL, 'Cerqueira Cesar', 'Sao Paulo', 'SP'),
('04004-000', 'Av. Ibirapuera', '1500', 'Bloco B', 'Moema', 'Sao Paulo', 'SP'),
('03080-000', 'Rua Tuiuti', '900', NULL, 'Tatuape', 'Sao Paulo', 'SP'),
('02011-000', 'Av. Cruzeiro do Sul', '1200', 'Apto 12', 'Santana', 'Sao Paulo', 'SP'),
('05001-000', 'Rua Guaicurus', '300', NULL, 'Lapa', 'Sao Paulo', 'SP'),
('04711-130', 'Av. Santo Amaro', '2500', 'Sala 5', 'Santo Amaro', 'Sao Paulo', 'SP'),
('09520-000', 'Rua Marechal Deodoro', '600', NULL, 'Centro', 'Sao Caetano do Sul', 'SP'),
('09015-000', 'Av. Industrial', '400', 'Apto 81', 'Jardim', 'Santo Andre', 'SP'),
('06010-000', 'Rua Antonio Agu', '200', NULL, 'Centro', 'Osasco', 'SP'),
('01001-000', 'Praca da Se', '10', NULL, 'Se', 'Sao Paulo', 'SP'),
('04101-000', 'Rua Vergueiro', '1800', 'Apto 33', 'Vila Mariana', 'Sao Paulo', 'SP'),
('05650-000', 'Av. Giovanni Gronchi', '3100', NULL, 'Morumbi', 'Sao Paulo', 'SP');

INSERT INTO paciente (nome_completo, cpf, data_nascimento, tipo_atendimento, id_endereco, observacoes_gerais, ativo) VALUES
('Ana Paula Silva', '222.222.222-01', '1990-05-12', 'particular', 1, 'Prefere consultas no periodo da manha', TRUE),
('Bruno Henrique Santos', '222.222.222-02', '1985-11-03', 'convenio', 2, NULL, TRUE),
('Carla Cristina Oliveira', '222.222.222-03', '2018-02-20', 'misto', 3, 'Paciente pediatrico', TRUE),
('Diego Fernando Pereira', '222.222.222-04', '1978-08-19', 'particular', 4, NULL, TRUE),
('Elena Rodrigues', '222.222.222-05', '1995-01-30', 'convenio', 5, NULL, TRUE),
('Felipe Augusto Martins', '222.222.222-06', '2019-09-14', 'convenio', 6, 'Acompanhado pela mae', TRUE),
('Gabriela Nunes', '222.222.222-07', '1988-04-25', 'particular', 7, NULL, TRUE),
('Henrique Carvalho', '222.222.222-08', '1965-12-07', 'misto', 8, 'Uso de anticoagulante', TRUE),
('Isabela Gomes', '222.222.222-09', '1999-07-16', 'convenio', 9, NULL, TRUE),
('Joao Pedro Ribeiro', '222.222.222-10', '1992-03-11', 'particular', 10, NULL, TRUE),
('Karina Monteiro', '222.222.222-11', '1982-06-22', 'convenio', 11, NULL, TRUE),
('Leonardo Barros', '222.222.222-12', '1974-10-04', 'particular', 12, NULL, TRUE),
('Monica Teixeira', '222.222.222-13', '1991-12-29', 'misto', 13, NULL, TRUE),
('Nathan Cunha', '222.222.222-14', '2001-08-08', 'convenio', 14, NULL, TRUE),
('Olivia Duarte', '222.222.222-15', '1986-03-27', 'particular', 15, 'Inativo para limpeza de base', FALSE);

INSERT INTO telefone (id_paciente, numero, tipo, principal, whatsapp) VALUES
(1, '(11) 99999-0001', 'celular', TRUE, TRUE),
(2, '(11) 99999-0002', 'celular', TRUE, TRUE),
(3, '(11) 99999-0003', 'celular', TRUE, TRUE),
(4, '(11) 99999-0004', 'celular', TRUE, FALSE),
(5, '(11) 99999-0005', 'celular', TRUE, TRUE),
(6, '(11) 99999-0006', 'celular', TRUE, TRUE),
(7, '(11) 99999-0007', 'celular', TRUE, TRUE),
(8, '(11) 2222-0008', 'fixo', TRUE, FALSE),
(9, '(11) 99999-0009', 'celular', TRUE, TRUE),
(10, '(11) 99999-0010', 'celular', TRUE, TRUE),
(11, '(11) 99999-0011', 'celular', TRUE, TRUE),
(12, '(11) 99999-0012', 'comercial', TRUE, FALSE),
(13, '(11) 99999-0013', 'celular', TRUE, TRUE),
(14, '(11) 99999-0014', 'celular', TRUE, TRUE),
(15, '(11) 99999-0015', 'celular', TRUE, FALSE);

INSERT INTO responsavel (nome, cpf, telefone, parentesco) VALUES
('Cristina Oliveira', '333.333.333-01', '(11) 98888-0001', 'Mae'),
('Marcos Martins', '333.333.333-02', '(11) 98888-0002', 'Pai'),
('Sandra Carvalho', '333.333.333-03', '(11) 98888-0003', 'Conjuge'),
('Roberto Duarte', '333.333.333-04', '(11) 98888-0004', 'Pai');

INSERT INTO paciente_responsavel (id_paciente, id_responsavel, responsavel_legal) VALUES
(3, 1, TRUE), (6, 2, TRUE), (8, 3, FALSE), (15, 4, TRUE);

INSERT INTO convenio (nome, cnpj, telefone, ativo) VALUES
('OdontoPrev', '57.649.417/0001-25', '0800-702-9000', TRUE),
('Amil Dental', '29.309.127/0001-79', '0800-701-0100', TRUE),
('SulAmerica Odonto', '01.685.053/0001-56', '0800-722-0500', TRUE);

INSERT INTO plano_convenio (id_convenio, nome_plano, ativo) VALUES
(1, 'Dental Essencial', TRUE), (1, 'Dental VIP', TRUE),
(2, 'Amil L400', TRUE), (2, 'Amil S600', TRUE),
(3, 'Odonto Prestige', TRUE), (3, 'Odonto Basico', TRUE);

INSERT INTO paciente_convenio (id_paciente, id_plano_convenio, numero_carterinha, validade, ativo) VALUES
(2, 1, 'OP-0001', '2027-12-31', TRUE),
(3, 3, 'AM-0002', '2027-06-30', TRUE),
(5, 2, 'OP-0003', '2027-12-31', TRUE),
(6, 5, 'SA-0004', '2026-12-31', TRUE),
(8, 4, 'AM-0005', '2028-03-31', TRUE),
(9, 1, 'OP-0006', '2027-09-30', TRUE),
(11, 6, 'SA-0007', '2027-05-31', TRUE),
(14, 3, 'AM-0008', '2027-11-30', TRUE);

INSERT INTO indicacao_paciente (id_paciente, id_indicador, nome_indicador_externo, data_indicacao) VALUES
(2, 1, NULL, '2026-01-15'),
(5, NULL, 'Instagram Clinica', '2026-02-10'),
(7, 2, NULL, '2026-03-05'),
(10, NULL, 'Google Ads', '2026-04-12'),
(13, 4, NULL, '2026-05-20');

INSERT INTO preferencia_paciente (id_paciente, descricao, horario_preferido, atualizado_em) VALUES
(1, 'Lembrar via WhatsApp 24h antes', '08:00-11:00', '2026-01-10 09:00:00'),
(2, 'Mesmo dentista sempre', '14:00-18:00', '2026-02-14 10:30:00'),
(3, 'Sala infantil', '09:00-11:00', '2026-03-01 08:45:00'),
(8, 'Evitar longas esperas', '08:30-10:30', '2026-04-02 11:15:00'),
(10, 'Ultimo horario do dia', '17:00-19:00', '2026-05-05 16:00:00');

INSERT INTO anamnese (id_paciente, data_registro, gestante, observacoes, id_funcionario) VALUES
(1, '2026-01-12 09:00:00', FALSE, 'Sem queixas sistemicas', 5),
(2, '2026-01-20 14:00:00', FALSE, 'Hipertenso controlado', 5),
(3, '2026-02-22 09:30:00', FALSE, 'Acompanhamento preventivo', 6),
(4, '2026-03-10 10:00:00', FALSE, 'Fumante leve', 5),
(5, '2026-03-18 15:00:00', TRUE, 'Segundo trimestre gestacional', 6),
(6, '2026-04-05 09:00:00', FALSE, 'Sem alergias conhecidas', 5),
(7, '2026-04-19 11:00:00', FALSE, 'Sensibilidade dentinaria', 5),
(8, '2026-05-03 08:30:00', FALSE, 'Cardiopata em uso de AAS', 6),
(9, '2026-05-15 16:00:00', FALSE, 'Sem intercorrencias', 5),
(10, '2026-06-01 17:00:00', FALSE, 'Bruxismo noturno', 5);

INSERT INTO paciente_alergia (id_paciente, id_alergia, gravidade, observacoes) VALUES
(2, 1, 'moderada', 'Urticaria'),
(5, 2, 'grave', 'Evitar beta-lactamicos'),
(8, 4, 'moderada', 'Avisar radiologia'),
(10, 3, 'leve', 'Usar luva vinil/nitrila'),
(12, 5, 'grave', 'Solicitar teste');

INSERT INTO paciente_doenca (id_paciente, id_doenca, observacoes, ativa) VALUES
(2, 1, 'PA monitorada', TRUE),
(8, 1, 'Acompanhamento cardiologico', TRUE),
(8, 2, 'HBA1c 6.8%', TRUE),
(4, 3, 'Crises raras', TRUE),
(7, 4, 'Em tratamento', TRUE);

INSERT INTO paciente_medicamento (id_paciente, id_medicamento, dose, frequencia, uso_continuo) VALUES
(2, 1, '50mg', '1x ao dia', TRUE),
(8, 1, '50mg', '1x ao dia', TRUE),
(8, 2, '850mg', '2x ao dia', TRUE),
(5, 3, '500mg', '8/8h', FALSE),
(7, 4, '600mg', 'Se dor', FALSE);

INSERT INTO condicao_clinica (id_paciente, tipo, descricao, data_registro, ativa) VALUES
(1, 'estetica', 'Manchas leves no esmalte', '2026-01-12', TRUE),
(2, 'periodontal', 'Gengivite localizada', '2026-01-20', TRUE),
(4, 'oclusal', 'Desgaste incisal', '2026-03-10', TRUE),
(8, 'cirurgica', 'Risco hemorragico moderado', '2026-05-03', TRUE),
(10, 'atm', 'Estalido bilateral', '2026-06-01', TRUE);

INSERT INTO alerta_clinico (id_paciente, descricao, nivel, ativo, criado_em) VALUES
(5, 'Alergia grave a penicilina', 'critico', TRUE, '2026-03-18 15:05:00'),
(8, 'Cardiopata + anticoagulante', 'alto', TRUE, '2026-05-03 08:40:00'),
(12, 'Reacao a lidocaina', 'critico', TRUE, '2026-05-10 10:00:00'),
(2, 'Aferir PA antes da anestesia', 'medio', TRUE, '2026-01-20 14:10:00'),
(10, 'Usar luva sem latex', 'baixo', TRUE, '2026-06-01 17:05:00');

INSERT INTO agendamento (id_paciente, id_dentista, id_sala, id_status_agendamento, inicio, fim, canal, criado_em) VALUES
(1, 1, 1, 4, '2026-06-10 09:00:00', '2026-06-10 09:45:00', 'whatsapp', '2026-06-01 10:00:00'),
(2, 1, 1, 4, '2026-06-11 10:00:00', '2026-06-11 11:00:00', 'telefone', '2026-06-02 11:00:00'),
(3, 2, 2, 4, '2026-06-12 09:30:00', '2026-06-12 10:00:00', 'presencial', '2026-06-03 09:00:00'),
(4, 3, 4, 4, '2026-06-15 14:00:00', '2026-06-15 15:30:00', 'site', '2026-06-04 13:00:00'),
(5, 4, 1, 4, '2026-06-16 15:00:00', '2026-06-16 16:00:00', 'whatsapp', '2026-06-05 15:00:00'),
(6, 2, 2, 5, '2026-06-17 09:00:00', '2026-06-17 09:30:00', 'telefone', '2026-06-06 09:00:00'),
(7, 1, 1, 4, '2026-06-18 11:00:00', '2026-06-18 11:50:00', 'whatsapp', '2026-06-07 12:00:00'),
(8, 3, 4, 4, '2026-06-19 08:30:00', '2026-06-19 10:00:00', 'presencial', '2026-06-08 10:00:00'),
(9, 4, 2, 2, '2026-12-21 10:00:00', '2026-12-21 10:45:00', 'whatsapp', '2026-12-15 14:00:00'),
(10, 1, 1, 1, '2026-12-22 17:00:00', '2026-12-22 17:50:00', 'site', '2026-12-16 16:00:00'),
(11, 2, 2, 3, '2026-12-20 15:00:00', '2026-12-20 15:30:00', 'telefone', '2026-12-18 09:00:00'),
(12, 3, 4, 5, '2026-06-22 14:00:00', '2026-06-22 15:00:00', 'whatsapp', '2026-06-10 11:00:00');

INSERT INTO agendamento_procedimento (id_agendamento, id_tipo_procedimento, duracao_prevista_min) VALUES
(1, 2, 45), (2, 3, 60), (3, 6, 30), (4, 4, 90), (5, 8, 60), (8, 5, 90);

INSERT INTO remarcacao (id_agendamento, fim_anterior, inicio_novo, fim_novo, motivo, registrado_em, id_funcionario) VALUES
(2, '2026-06-11 09:30:00', '2026-06-11 10:00:00', '2026-06-11 11:00:00', 'Transito', '2026-06-11 08:00:00', 5),
(9, '2026-12-21 09:45:00', '2026-12-21 10:00:00', '2026-12-21 10:45:00', 'Ajuste de grade', '2026-12-17 10:00:00', 5),
(10, '2026-12-22 16:50:00', '2026-12-22 17:00:00', '2026-12-22 17:50:00', 'Pedido do paciente', '2026-12-18 11:00:00', 5);

INSERT INTO cancelamento (id_agendamento, motivo, solicitado_em, antecedencia_minutos, id_funcionario) VALUES
(6, 'Febre da crianca', '2026-06-17 07:00:00', 120, 5),
(12, 'Viagem de trabalho', '2026-06-20 09:00:00', 3180, 5);

INSERT INTO prontuario (id_paciente, data_abertura, observacoes) VALUES
(1, '2026-01-12', 'Prontuario principal'),
(2, '2026-01-20', 'Acompanhamento periodontal'),
(3, '2026-02-22', 'Odontopediatria'),
(4, '2026-03-10', 'Endodontia'),
(5, '2026-03-18', 'Estetica'),
(7, '2026-04-19', 'Sensibilidade'),
(8, '2026-05-03', 'Implantodontia'),
(9, '2026-05-15', 'Preventivo');

INSERT INTO atendimento (id_agendamento, id_prontuario, id_dentista, inicio_real, fim_real, observacoes) VALUES
(1, 1, 1, '2026-06-10 09:05:00', '2026-06-10 09:48:00', 'Sem intercorrencias'),
(2, 2, 1, '2026-06-11 10:10:00', '2026-06-11 11:05:00', 'PA 128x82 mmHg'),
(3, 3, 2, '2026-06-12 09:35:00', '2026-06-12 10:02:00', 'Colaborativa'),
(4, 4, 3, '2026-06-15 14:05:00', '2026-06-15 15:35:00', 'Canais localizados'),
(5, 5, 4, '2026-06-16 15:02:00', '2026-06-16 15:58:00', 'Sem sensibilidade'),
(8, 7, 3, '2026-06-19 08:40:00', '2026-06-19 10:05:00', 'Hemostasia adequada');

INSERT INTO evolucao_clinica (id_atendimento, descricao, orientacao_retorno, data_registro) VALUES
(1, 'Profilaxia supragengival e polimento', 'Retorno em 6 meses', '2026-06-10 09:50:00'),
(2, 'Restauracao em resina composta face oclusal', 'Retorno em 30 dias', '2026-06-11 11:08:00'),
(4, 'Preparo biomecanico e medicacao intracanal', 'Retorno em 15 dias', '2026-06-15 15:40:00'),
(6, 'Instalacao de implante com torque 35 Ncm', 'Retorno em 7 dias para sutura', '2026-06-19 10:10:00');

INSERT INTO plano_tratamento (id_paciente, id_dentista, criado_em, status, observacoes) VALUES
(1, 1, '2026-06-10 10:00:00', 'aprovado', 'Plano preventivo'),
(2, 1, '2026-06-11 11:15:00', 'em_execucao', 'Restauracoes e raspagem'),
(4, 3, '2026-06-15 15:50:00', 'aprovado', 'Endodontia molar'),
(8, 3, '2026-06-19 10:20:00', 'em_execucao', 'Reabilitacao com implante');

INSERT INTO item_plano_tratamento (id_plano_tratamento, id_tipo_procedimento, id_dente, id_regiao, status, ordem) VALUES
(1, 2, NULL, 3, 'concluido', 1),
(2, 3, 2, NULL, 'concluido', 1),
(3, 4, 5, NULL, 'em_andamento', 1),
(4, 5, 6, NULL, 'em_andamento', 1);

INSERT INTO procedimento_realizado (id_atendimento, id_tipo_procedimento, id_dente, id_regiao, id_item_plano, descricao, realizado_em) VALUES
(1, 2, NULL, 3, 1, 'Profilaxia completa', '2026-06-10 09:30:00'),
(2, 3, 2, NULL, 2, 'Resina dente 16', '2026-06-11 10:45:00'),
(3, 4, 5, NULL, 3, 'Abertura e instrumentacao 36', '2026-06-15 15:00:00'),
(4, 5, 6, NULL, 4, 'Implante dente 46', '2026-06-19 09:30:00');

INSERT INTO procedimento_material (id_procedimento_realizado, id_material, quantidade, observacoes) VALUES
(1, 6, 0.250, 'Pasta profilatica'),
(2, 1, 0.150, 'Cor A2'),
(3, 4, 1.000, 'Caixa principal'),
(4, 5, 2.000, 'Sutura simples');

INSERT INTO exame_radiologico (id_atendimento, tipo, solicitado_em, realizado_em, resultado, arquivo_url) VALUES
(4, 'Periapical', '2026-06-15 14:10:00', '2026-06-15 14:15:00', 'Raizes integras', 'https://storage.clinica.local/rx/at4-periapical.dcm'),
(6, 'Panoramica', '2026-06-18 10:00:00', '2026-06-18 16:00:00', 'Altura ossea favoravel', 'https://storage.clinica.local/rx/at6-panoramica.pdf');

INSERT INTO orcamento (id_plano_tratamento, criado_em, validade, status, desconto_tipo, desconto_valor, total, id_condicao_parcelamento) VALUES
(1, '2026-06-10 10:05:00', '2026-07-10', 'aprovado', 'valor', 20.00, 200.00, 1),
(4, '2026-06-19 10:30:00', '2026-07-19', 'aprovado', 'percentual', 5.00, 2280.00, 2);

INSERT INTO item_orcamento (id_orcamento, id_item_plano, quantidade, valor_unitario, subtotal) VALUES
(1, 1, 1, 220.00, 220.00),
(2, 4, 1, 2400.00, 2400.00);

INSERT INTO desconto (id_orcamento, tipo, valor, motivo) VALUES
(1, 'valor', 20.00, 'Campanha preventiva'),
(2, 'percentual', 5.00, 'Fidelidade');

INSERT INTO aprovacao_orcamento (id_orcamento, decisao, data_decisao, assinatura_url, observacoes) VALUES
(1, 'aprovado', '2026-06-10 10:15:00', 'https://storage.clinica.local/assinaturas/orc1.png', 'Assinado em tablet'),
(2, 'aprovado', '2026-06-19 10:40:00', 'https://storage.clinica.local/assinaturas/orc2.png', 'Aprovado pelo paciente');

INSERT INTO guia_convenio (id_paciente_convenio, numero_guia, emissao, envio, status, valor_solicitado) VALUES
(1, 'GUIA-2026-0001', '2026-06-11', '2026-06-12', 'autorizada', 280.00),
(5, 'GUIA-2026-0002', '2026-06-19', '2026-06-20', 'glosada_parcial', 2400.00);

INSERT INTO item_guia_convenio (id_guia_convenio, id_procedimento_realizado, valor_cobrado, valor_aprovado) VALUES
(1, 2, 280.00, 280.00),
(2, 4, 2400.00, 1800.00);

INSERT INTO repasse_convenio (id_guia_convenio, recebido_em, valor_recebido, referencia) VALUES
(1, '2026-07-05 14:00:00', 280.00, 'Lote-OP-778');

INSERT INTO glosa_convenio (id_item_guia, data_glosa, valor_glosado, motivo, status) VALUES
(2, '2026-07-10', 600.00, 'Divergencia de tabela TUSS', 'em_recurso');

INSERT INTO recurso_glosa (id_glosa, protocolado_em, justificativa, status, valor_recuperado) VALUES
(1, '2026-07-15 11:00:00', 'Enviado laudo e radiografia panoramica', 'em_analise', NULL);

INSERT INTO conta_receber (id_paciente, id_orcamento, id_guia_convenio, origem, valor_total, emissao, status) VALUES
(1, 1, NULL, 'particular', 200.00, '2026-06-10', 'quitada'),
(8, 2, 2, 'convenio', 2280.00, '2026-06-19', 'parcial');

INSERT INTO parcela (id_conta_receber, numero, vencimento, valor, id_status_pagamento) VALUES
(1, 1, '2026-06-10', 200.00, 2),
(2, 1, '2026-07-19', 760.00, 2),
(2, 2, '2026-08-19', 760.00, 1),
(2, 3, '2026-09-19', 760.00, 1);

INSERT INTO pagamento (id_parcela, id_forma_pagamento, pago_em, valor_pago, referencia) VALUES
(1, 1, '2026-06-10 10:20:00', 200.00, 'PIX-E2E-001'),
(2, 3, '2026-07-19 15:10:00', 760.00, 'NSU-998877');

INSERT INTO movimentacao_financeira (id_pagamento, id_repasse, data_movimento, tipo, valor, descricao) VALUES
(1, NULL, '2026-06-10 10:20:00', 'entrada', 200.00, 'Recebimento PIX Orcamento #1'),
(NULL, 1, '2026-07-05 14:00:00', 'entrada', 280.00, 'Repasse convenio Guia #1');

SELECT DISTINCT tipo_atendimento FROM paciente;

SELECT id_paciente, nome_completo, cpf, data_nascimento
FROM paciente
WHERE ativo = TRUE
  AND nome_completo LIKE '%Silva%'
ORDER BY nome_completo ASC;

SELECT id_agendamento, id_paciente, inicio, fim
FROM agendamento
ORDER BY inicio DESC
LIMIT 5 OFFSET 0;

SELECT
    a.id_agendamento,
    p.nome_completo AS paciente,
    f.nome AS dentista,
    s.nome AS sala,
    sa.nome AS status_agenda,
    a.inicio,
    COALESCE(t.numero, 'Sem telefone') AS telefone
FROM agendamento a
INNER JOIN paciente p ON p.id_paciente = a.id_paciente
INNER JOIN dentista d ON d.id_dentista = a.id_dentista
INNER JOIN funcionario f ON f.id_funcionario = d.id_funcionario
LEFT JOIN sala s ON s.id_sala = a.id_sala
INNER JOIN status_agendamento sa ON sa.id_status_agendamento = a.id_status_agendamento
LEFT JOIN telefone t ON t.id_paciente = p.id_paciente AND t.principal = TRUE;

SELECT
    COALESCE(c.nome, 'TOTAL GERAL') AS convenio,
    COUNT(gc.id_guia_convenio) AS qtd_guias,
    SUM(gc.valor_solicitado) AS total_solicitado
FROM guia_convenio gc
INNER JOIN paciente_convenio pc ON pc.id_paciente_convenio = gc.id_paciente_convenio
INNER JOIN plano_convenio pl ON pl.id_plano_convenio = pc.id_plano_convenio
INNER JOIN convenio c ON c.id_convenio = pl.id_convenio
GROUP BY c.nome WITH ROLLUP
HAVING COUNT(gc.id_guia_convenio) >= 1 OR c.nome IS NULL;

SELECT p.id_paciente, p.nome_completo
FROM paciente p
WHERE EXISTS (
    SELECT 1 FROM alerta_clinico ac
    WHERE ac.id_paciente = p.id_paciente
      AND ac.ativo = TRUE
      AND ac.nivel = 'critico'
);

SELECT p.id_paciente, p.nome_completo
FROM paciente p
WHERE NOT EXISTS (
    SELECT 1 FROM agendamento a WHERE a.id_paciente = p.id_paciente
);

WITH faturamento_dentista AS (
    SELECT
        f.nome AS dentista,
        YEAR(mf.data_movimento) AS ano,
        MONTH(mf.data_movimento) AS mes,
        SUM(CASE WHEN mf.tipo = 'entrada' THEN mf.valor ELSE -mf.valor END) AS saldo
    FROM movimentacao_financeira mf
    LEFT JOIN pagamento pg ON pg.id_pagamento = mf.id_pagamento
    LEFT JOIN parcela pa ON pa.id_parcela = pg.id_parcela
    LEFT JOIN conta_receber cr ON cr.id_conta_receber = pa.id_conta_receber
    LEFT JOIN orcamento o ON o.id_orcamento = cr.id_orcamento
    LEFT JOIN plano_tratamento pt ON pt.id_plano_tratamento = o.id_plano_tratamento
    LEFT JOIN dentista d ON d.id_dentista = pt.id_dentista
    LEFT JOIN funcionario f ON f.id_funcionario = d.id_funcionario
    GROUP BY f.nome, YEAR(mf.data_movimento), MONTH(mf.data_movimento)
)
SELECT
    dentista,
    ano,
    mes,
    saldo,
    RANK() OVER (PARTITION BY ano, mes ORDER BY saldo DESC) AS ranking_mes,
    SUM(saldo) OVER (ORDER BY ano, mes ROWS UNBOUNDED PRECEDING) AS saldo_acumulado
FROM faturamento_dentista;

SELECT p.id_paciente, p.nome_completo, ult.data_registro, ult.gestante
FROM paciente p
LEFT JOIN LATERAL (
    SELECT an.data_registro, an.gestante
    FROM anamnese an
    WHERE an.id_paciente = p.id_paciente
    ORDER BY an.data_registro DESC
    LIMIT 1
) ult ON TRUE;

SELECT id_paciente, inicio AS data_evento, 'agendamento' AS origem FROM agendamento
UNION ALL
SELECT id_paciente, data_registro AS data_evento, 'anamnese' AS origem FROM anamnese
ORDER BY data_evento DESC;

SELECT
    cr.id_conta_receber,
    SUM(CASE WHEN sp.nome = 'pendente'  THEN pa.valor ELSE 0 END) AS pendente,
    SUM(CASE WHEN sp.nome = 'pago'      THEN pa.valor ELSE 0 END) AS pago,
    SUM(CASE WHEN sp.nome = 'parcial'   THEN pa.valor ELSE 0 END) AS parcial,
    SUM(CASE WHEN sp.nome = 'cancelado' THEN pa.valor ELSE 0 END) AS cancelado
FROM parcela pa
INNER JOIN conta_receber cr ON cr.id_conta_receber = pa.id_conta_receber
INNER JOIN status_pagamento sp ON sp.id_status_pagamento = pa.id_status_pagamento
GROUP BY cr.id_conta_receber;

CREATE OR REPLACE VIEW vw_resumo_financeiro_paciente AS
SELECT
    p.id_paciente,
    p.nome_completo,
    COUNT(DISTINCT cr.id_conta_receber) AS qtd_contas,
    COALESCE(SUM(cr.valor_total), 0) AS total_contas,
    COALESCE(SUM(pa.valor), 0) AS total_parcelas
FROM paciente p
LEFT JOIN conta_receber cr ON cr.id_paciente = p.id_paciente
LEFT JOIN parcela pa ON pa.id_conta_receber = cr.id_conta_receber
GROUP BY p.id_paciente, p.nome_completo;

SELECT * FROM vw_resumo_financeiro_paciente;

SELECT id_paciente, observacoes_gerais AS antes FROM paciente WHERE id_paciente = 1;

UPDATE paciente
SET observacoes_gerais = 'Atualizado em revisao cadastral'
WHERE id_paciente = 1;

SELECT id_paciente, observacoes_gerais AS depois FROM paciente WHERE id_paciente = 1;

UPDATE item_guia_convenio ig
INNER JOIN guia_convenio gc ON gc.id_guia_convenio = ig.id_guia_convenio
SET ig.valor_aprovado = ig.valor_cobrado
WHERE gc.status = 'autorizada'
  AND ig.valor_aprovado IS NULL;

UPDATE alerta_clinico
SET ativo = FALSE
WHERE id_alerta = 5;

INSERT INTO especialidade (nome) VALUES ('Clinica Geral'), ('Prótese Dentaria') AS novo
ON DUPLICATE KEY UPDATE nome = novo.nome;

START TRANSACTION;

DELETE FROM preferencia_paciente
WHERE id_paciente = 10
  AND horario_preferido = '17:00-19:00';

DELETE FROM item_orcamento
WHERE id_item_plano IS NULL
  AND subtotal = 0;
