## Vídeo
### Explicativo
https://youtu.be/iNlRrvnTvgY

## Informações da entrega
### Sobre
* Criação da página de login e uma página específica a cada usuário
* Mensagens de Feedback ao usuário
* Autenticação do usuário (login)
* Áreas restritas da aplicação
* Testes das funcionalidades implementadas

### PRs da Entrega
[Autenticação do Gestor](https://github.com/PHChemin/frotafacil/pull/9)  
[Autenticação do Motorista](https://github.com/PHChemin/frotafacil/pull/11)
  
### Dados dos usuários
 Para os dados de usuários foi criado um populate, neste populate é criado dois usuários, um gestor e um motorista.  
 Para popular o banco de dados execute os seguintes comandos:  
```
./run db:reset  
```
```
./run db:populate
```

### Dados de Login Gestor
CPF:  
```
12345678901  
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
