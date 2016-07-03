drop schema sistemacoordenacao;
create database SistemaCoordenacao;

use SistemaCoordenacao;

create table Disciplina( id int primary key auto_increment not null, nome varchar(20), ementa text );





create table Curso( id int not null primary key auto_increment, nome varchar(50) );

create table DisciplinaCurso( id int not null primary key auto_increment, curso_id int references curso(id), disciplina_id int references disciplina(id) );

create table PeriodoSolicitacao ( id int auto_increment primary key, data_inicio timestamp not null, date_fim timestamp not null );


create table Usuario(id int primary key auto_increment not null, nome varchar(30), matricula varchar(10), tipo varchar(11), coordenador boolean);


create table Solicitacao( id int primary key auto_increment not null, protocolo varchar(255), tipo varchar(20), estado varchar(20), observacao text, justificativa text, aluno int, disciplina int, constraint solicita_aluno foreign key (aluno) references Usuario (id), constraint solicita_disciplina foreign key (disciplina) references Disciplina (id) );

create table Documento( id int not null primary key auto_increment, arquivo longblob, solicitacao int, nome varchar(100), tamanho bigint, constraint documento_solicitacao foreign key (solicitacao) references solicitacao (id) );

alter table solicitacao drop foreign key solicita_aluno;

alter table solicitacao drop aluno;

alter table solicitacao add usuario int;

alter table solicitacao add constraint solicita_usuario foreign key (usuario) references Usuario (id);

alter table disciplina change nome nome varchar(50);

alter table solicitacao add nome_disciplina varchar(50);

alter table PeriodoSolicitacao change date_fim data_fim timestamp;

alter table solicitacao add data_prova date;

alter table disciplina add professor int(11);

alter table disciplina add coordenador int(11);

alter table disciplina add foreign key (professor) references Usuario(id);

ALTER TABLE solicitacao DROP COLUMN nome_disciplina;


ALTER TABLE sistemacoordenacao.solicitacao ADD COLUMN professor INT NULL AFTER data_prova, ADD INDEX solicita_professor_idx(professor ASC); ALTER TABLE sistemacoordenacao.solicitacao ADD CONSTRAINT solicita_professor FOREIGN KEY (professor) REFERENCES sistemacoordenacao.usuario (id) ON DELETE NO ACTION ON UPDATE NO ACTION;

ALTER TABLE sistemacoordenacao.periodosolicitacao CHANGE COLUMN data_inicio data_inicio DATE NOT NULL , CHANGE COLUMN data_fim data_fim DATE NULL ;

alter table curso add coordenador int;
alter table solicitacao add coordenador int;
alter table usuario add curso int;

alter table usuario add email varchar(60);

insert into Usuario values(1,'Bruno', '123', 'Aluno', 0, 1, 'bruno.scheltzke@restinga.ifrs.edu.br'); insert into Usuario values(null,'Paula', '456', 'Aluno', 0, 1, 'paula.bol@restinga.ifrs.edu.br'); insert into Usuario values(null,'Thiago', '789', 'Aluno',0, 2, 'tmcosta@restinga.ifrs.edu.br'); insert into Usuario values(null,'Andrei', '012', 'Aluno', 0, 3, 'ardlsdandrade@restinga.ifrs.edu.br'); insert into Usuario values(null,'Jorge', '134', 'Professor', 0, null, 'teste@tes.com'); insert into Usuario values(null,'Marcos', '145', 'Professor', 1, null, 'teste@teste.com'); insert into Usuario values(null,'Roger', '157', 'cre', 0, null, 'cre123cre@gmail.com');

insert curso (nome, coordenador) values ('Analise e Desenvolvimento de Sistemas', 6);

insert curso (nome) values ('Eletronica Industrial');

insert curso (nome) values ('Gestão Desportiva e de Lazer');

insert curso (nome) values ('Informatica Para Internet');

insert curso (nome) values ('Administração');

insert disciplina (nome, ementa) values ('Desenvolvimento de Sistemas 1', 'Ferramentas ágeis para Desenvolvimento Baseado em Componentes. Padrões de Projeto e Frameworks. Programação Baseada em Componentes. Mapeamento ObjetoRelacional: JPA e Hibernate. Padrões de Projeto: DAO e Thread Local. Introdução ao Framework JavaServer Faces . suporte a Ajax . Rich Internet Applications.');

insert disciplina (nome, ementa) values ('Análise e Projeto de Sistemas ','Introdução à análise e projeto de sistemas. Caracterização e aplicação de metodologias e ferramentas de modelagem de sistemas orientados a objetos. Apresentação e aplicação de uma metodologia desenvolvimento de sistemas de software.');

insert disciplina (nome, ementa) values ('Matemática Discreta','Teoria dos Conjuntos. Lógica Proposicional. Polinômios. Sequências Numéricas. Indução Matemática.');

insert disciplina (nome, ementa) values ('Português Instrumental','Leitura, interpretação e produção de textos. Coesão e coerência textuais. Texto dissertativo de caráter científico. Texto informativo técnico. Normas gramaticais usuais. Gêneros textuais: resumo, resenha, artigo acadêmico, relatório, monografia. Referenciação bibliográfica. Oratória. Recursos audiovisuais: regras básicas para a produção de exposições orais.');

insert disciplina (nome, ementa) values ('Programação 2','Classes e Objetos conceitos avançados. Herança. Interfaces e Polimorfismo. Encapsulamento de Dados. Sobrecarga e Sob-escrita de Métodos. Tratamento de Exceções e Erros. Linguagem de Programação Orientada a Objeto.');

insert disciplinacurso (curso_id, disciplina_id) values (1,1);

insert disciplinacurso (curso_id, disciplina_id) values (1,2);

insert disciplinacurso (curso_id, disciplina_id) values (1,3);

insert disciplinacurso (curso_id, disciplina_id) values (1,4);

insert disciplinacurso (curso_id, disciplina_id) values (1,5);

insert disciplinacurso (curso_id, disciplina_id) values (2,3);

insert disciplinacurso (curso_id, disciplina_id) values (3,3);

insert disciplinacurso (curso_id, disciplina_id) values (3,4);

insert disciplinacurso (curso_id, disciplina_id) values (4,3);

insert disciplinacurso (curso_id, disciplina_id) values (4,4);

insert disciplinacurso (curso_id, disciplina_id) values (5,3);

insert disciplinacurso (curso_id, disciplina_id) values (5,4);

delete from usuario where matricula = '123';
delete from usuario where matricula = 'safdsfda';
insert into usuario values(null,'Bruno', '123', 'Aluno', 0);


CREATE TABLE `sistemacoordenacao`.`disciplina_Professor` (
  `id` INT NOT NULL,
  `id_professor` INT NULL,
  `id_Disciplina` INT NULL,
  PRIMARY KEY (`id`),
  INDEX `meupastelmaisbarato_idx` (`id_professor` ASC),
  INDEX `meupastelmenosbarato_idx` (`id_Disciplina` ASC),
  CONSTRAINT `meupastelmaisbarato`
    FOREIGN KEY (`id_professor`)
    REFERENCES `sistemacoordenacao`.`Usuario` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `meupastelmenosbarato`
    FOREIGN KEY (`id_Disciplina`)
    REFERENCES `sistemacoordenacao`.`disciplina` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION);

INSERT INTO `sistemacoordenacao`.`disciplina_professor` (`id`, `id_professor`, `id_Disciplina`) VALUES ('1', '5', '1');
INSERT INTO `sistemacoordenacao`.`disciplina_professor` (`id`, `id_professor`, `id_Disciplina`) VALUES ('2', '6', '2');
INSERT INTO `sistemacoordenacao`.`disciplina_professor` (`id`, `id_professor`, `id_Disciplina`) VALUES ('3', '5', '3');
INSERT INTO `sistemacoordenacao`.`disciplina_professor` (`id`, `id_professor`, `id_Disciplina`) VALUES ('4', '6', '4');
INSERT INTO `SistemaCoordenacao`.`disciplina_Professor` (`id`, `id_professor`, `id_Disciplina`) VALUES ('5', '5', '5');
INSERT INTO `SistemaCoordenacao`.`disciplina_Professor` (`id`, `id_professor`, `id_Disciplina`) VALUES ('6', '6', '5');

