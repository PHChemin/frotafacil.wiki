## Vídeo
### Explicativo
https://youtu.be/XKTfCOhPBo0

## Informações da entrega
### Sobre
* Página de perfil do motorista
* Avatar do motista (Padrão e customizado pelo mesmo)
* Opção para alterar as informações de perfil (Gênero e CNH)
* Testes da feature

### PRs da Entrega
[Upload de Imagem](https://github.com/PHChemin/frotafacil/pull/23)   
[Upload de Imagem (testes)](https://github.com/PHChemin/frotafacil/pull/25)
  
### Dados dos usuários
 Para os dados de usuário foi criado um populate, onde é criado um motorista sem informações de seu perfil e avatar padrão.
 Para popular o banco de dados execute os seguintes comandos:  
```
./run db:reset  
```
```
./run db:populate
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

Browser
```
./run test:browser  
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
