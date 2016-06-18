create database SistemaCoordenacao;

use SistemaCoordenacao;

create table Usuario( id int primary key auto_increment not null, nome varchar(30), matricula varchar(10) );

create table Aluno( id int primary key not null, constraint aluno_usuario foreign key (id) references Usuario (id) );

create table Professor( id int primary key not null, coordenador boolean,constraint professor_usaurio foreign key (id) references Usuario (id) );

create table Disciplina( id int primary key auto_increment not null, nome varchar(20), ementa text );

create table Solicitacao( id int primary key auto_increment not null, protocolo varchar(255), tipo varchar(20), estado varchar(20), observacao text, justificativa text, aluno int, disciplina int, constraint solicita_aluno foreign key (aluno) references Aluno (id), constraint solicita_disciplina foreign key (disciplina) references Disciplina (id) );

create table Documento( id int not null primary key auto_increment, arquivo longblob, solicitacao int, nome varchar(100), tamanho bigint, constraint documento_solicitacao foreign key (solicitacao) references solicitacao (id) );

create table Curso( id int not null primary key auto_increment, nome varchar(50) );

create table DisciplinaCurso( id int not null primary key auto_increment, curso_id int references curso(id), disciplina_id int references disciplina(id) );

create table PeriodoSolicitacao ( id int auto_increment primary key, data_inicio timestamp not null, date_fim timestamp not null );

use SistemaCoordenacao;

alter table solicitacao drop foreign key solicita_aluno;

alter table solicitacao drop aluno;

alter table usuario add tipo varchar(20);

alter table solicitacao add usuario int;

alter table solicitacao add constraint solicita_usuario foreign key (usuario) references Usuario (id);

alter table disciplina change nome nome varchar(50);

alter table solicitacao add nome_disciplina varchar(50);

insert usuario (nome, matricula, tipo) values ('Thiago','123','Aluno');

insert usuario (nome, matricula, tipo) values ('Paula','456','Aluno');

insert usuario (nome, matricula, tipo) values ('Andrei','789','Aluno');

insert usuario (nome, matricula, tipo) values ('Bruno','147','Aluno');

insert usuario (nome, matricula, tipo) values ('Leonardo','987','Professor');

insert usuario (nome, matricula, tipo) values ('Eliana','654','Professor');

insert usuario (nome, matricula, tipo) values ('Regina','321','Professor');

insert usuario (nome, matricula, tipo) values ('Marcia','741','Professor');

insert curso (nome) values ('Analise e Desenvolvimento de Sistemas');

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

alter table PeriodoSolicitacao change date_fim data_fim timestamp;

alter table solicitacao add data_prova date;

use sistemacoordenacao;

create table CRE(

id int primary key not null,

constraint cre_usuario foreign key (id) references Usuario (id)

); insert usuario (nome, matricula, tipo) values ('Marta','000','cre');

alter table disciplina add professor int(11);

alter table disciplina add coordenador int(11);

alter table disciplina add foreign key (professor) references Professor(id);

alter table disciplina add foreign key (coordenador) references Professor(id);

ALTER TABLE solicitacao DROP COLUMN nome_disciplina;

alter table Professor add matricula int(11);

alter table Aluno add nome varchar(11);

alter table CRE add nome varchar(11);

alter table Professor add nome varchar(11);

alter table Aluno add matricula int (11);

alter table CRE add matricula int (11);

insert into Professor values (1, 'Jorge', 123, 0);

insert into Professor values (2, 'Matheus', 321, 1);

insert into Professor values (3, 'Wesley Safadao', 456, 0);

insert into Aluno values (1, 'Bruno', 321);

insert into Aluno values (2, 'Paula', 654);

insert into Aluno values (3, 'Thiago', 987);

insert into Aluno values (4, 'Andrei', 012);

insert into CRE values (1, 'Carlos', 320);

insert into CRE values (2, 'Rafaela', 321);

ALTER TABLE sistemacoordenacao.solicitacao ADD COLUMN professor INT NULL AFTER data_prova, ADD INDEX solicita_professor_idx(professor ASC); ALTER TABLE sistemacoordenacao.solicitacao ADD CONSTRAINT solicita_professor FOREIGN KEY (professor) REFERENCES sistemacoordenacao.professor (id) ON DELETE NO ACTION ON UPDATE NO ACTION;

ALTER TABLE sistemacoordenacao.periodosolicitacao CHANGE COLUMN data_inicio data_inicio DATE NOT NULL , CHANGE COLUMN data_fim data_fim DATE NULL ;


drop table aluno;
drop table cre;
drop table professor;
drop table usuario;


create table Usuario( id int primary key auto_increment not null, nome varchar(30), matricula varchar(10) );

create table Aluno( id int primary key not null, constraint aluno_usuario foreign key (id) references Usuario (id) );

create table Professor( id int primary key not null, coordenador boolean, constraint professor_usuario foreign key (id) references Usuario (id) );

create table cre( id int primary key not null, constraint cre_usuario foreign key (id) references Usuario (id) );

