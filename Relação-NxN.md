## Vídeo
### Explicativo
https://youtu.be/lXaVoxolGQQ

## Informações da entrega
### Sobre
* Página para gerenciamento das Rotas de um Caminhão
* Visualização das rotas atreladas à um caminhão em sua página de detalhes
* Criado o modelo Route (rotas)
* Criado o modelo TruckRoute
* Criada a relação NxN entre Truck e Route, através do hasMany com TrucksRoutes
* Remoção de uma TruckRoute caso o seu Truck seja deletado
* Testes de Browser, controller e model

### PRs da Entrega
[Relação NxN](https://github.com/PHChemin/frotafacil/pull/27)
  
### Dados dos usuários
 Para os dados de usuário foi criado um populate, onde é criado um motorista sem informações de seu perfil e avatar padrão.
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
