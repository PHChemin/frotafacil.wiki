## Vídeo
### Explicativo
https://youtu.be/8ou71Dy73PM

## Informações da entrega
### Sobre
* Criação do modelo Fleet
* Relação da Fleet com Manager
* Criação de uma view simples para mostrar as frotas do usuário
* Populate para criar as frotas automaticamente
* Testes das classes

### PRs da Entrega
[Relação 1xN](https://github.com/PHChemin/frotafacil/pull/13)  
  
### Dados dos usuários
 Para os dados de usuários e frota foram criados populates, neste populate é criado três usuários, dois gestor e um motorista.  
 Para um dos gestores foi criado quatro frotas e para outro gestor foi criado uma frota.
 Para popular o banco de dados execute os seguintes comandos:  
```
./run db:reset  
```
```
./run db:populate
```

### Dados de Login Gestor com 4 Frotas
CPF:  
```
12345678901  
```
SENHA
```
password123  
```
  
### Dados de Login Gestor com 1 Frota
CPF:  
```
12345678902  
```
SENHA
```
password123  
```
  
### Dados de Login Motorista
CPF:  
```
10987654321  
```
SENHA
```
password123  
```
  
### Testes
PHPUnit
```
./run test  
```
  
PHPCS
```
./run phpcs  
```
  
PHPSTAN
```
./run phpstan  
```

### Mais informaçoes
 Para mais informações consulte o arquivo run do repositório, nele consta todos os comando simplificados do projeto.
