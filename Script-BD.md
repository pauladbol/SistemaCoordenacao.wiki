`create database SistemaCoordenacao;`

`use SistemaCoordenacao;`

`create table Usuario( `
	`id int primary key auto_increment not null, `
    `nome varchar(30), `
    `matricula varchar(10) `
    `);`

`create table Aluno( `
	`id int primary key auto_increment not null, `
    `constraint aluno_usuario foreign key (id) references Usuario (id) `
    `);`

`create table Professor( `
	`id int primary key auto_increment not null, `
    `constraint aluno_professor foreign key (id) references Usuario (id) `
    `);`

`create table Disciplina( `
	`id int primary key auto_increment not null, `
    `nome varchar(20), `
    `ementa text`
	`);`

`create table Solicitacao( `
	`id int primary key auto_increment not null, `
    `protocolo int, `
    `tipo varchar(20), `
    `estado varchar(20), `
    `observacao text, `
    `jutificativa text, `
    `aluno int, `
    `disciplina int, `
    `constraint solicita_aluno foreign key (aluno) references Aluno (id), `
    `constraint solicita_disciplina foreign key (disciplina) references Disciplina (id) `
    `);`

`create table Documento( id int not null primary key auto_increment, `
	`arquivo longblob, `
    `solicitacao int, `
    `constraint documento_solicitacao foreign key (solicitacao) references solicitacao (id) `
    `);`

`create table Curso(`
	`id int not null primary key auto_increment, `
    `nome varchar(50)`
`);`

`create table DisciplinaCurso(`
	`id int not null primary key auto_increment, `
    `curso_id int references curso(id),`
    `disciplina_id int references disciplina(id)`
`);`

`create table PeriodoSolicitacao (`
	`id int auto_increment primary key,`
    `data_inicio timestamp not null,`
    `date_fim timestamp not null`
`);`

`alter table Documento add nome varchar(30), add tamanho bigint;`