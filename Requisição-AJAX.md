## Vídeo
### Explicativo
https://youtu.be/CugICGqtOZE

## Informações da entrega
### Sobre
* Buscando um motorista por CPF no cadastro do caminhão;
* Simulação de uma "API";
* Criado uma rota e controller para lidar com uma requisição assíncrona;
* Método que retorna o ID do motorista através da busca pelo CPF;
* Adicionado um campo CPF do Motorista e um botão Buscar;
* Teste de Browser para a feature

### PRs da Entrega
[PR Ajax](https://github.com/PHChemin/frotafacil/pull/29)
  
### Dados dos usuários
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
