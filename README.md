# Controle de Estoque

Aplicação desktop desenvolvida em **Python** para realizar o controle básico de insumos armazenados em estoque.

O sistema possui uma interface gráfica construída com **Tkinter** e utiliza um banco de dados **SQLite**, acessado através de uma conexão ODBC utilizando a biblioteca **pyodbc**.

## Funcionalidades

A aplicação permite realizar as seguintes operações:

- Adicionar um novo insumo ao estoque;
- Deletar um insumo;
- Registrar o consumo de determinada quantidade de um insumo;
- Visualizar as informações de um insumo;
- Consultar diferentes lotes de um mesmo produto.

Cada insumo possui as seguintes informações:

- Nome do produto;
- Quantidade;
- Data de validade;
- Lote.

## Tecnologias utilizadas

O projeto foi desenvolvido utilizando:

- Python 3
- Tkinter
- SQLite
- SQLite ODBC Driver
- pyodbc

## Estrutura do projeto

Uma possível estrutura de diretórios para o projeto é:

```text
controle-estoque/
│
├── controle_estoque.py
├── Estoque.db
├── README.md
├── requirements.txt
│
└── janela/
    ├── database.png
    ├── background.png
    ├── img0.png
    ├── img1.png
    ├── img2.png
    ├── img3.png
    ├── img_textBox0.png
    ├── img_textBox1.png
    ├── img_textBox2.png
    ├── img_textBox3.png
    └── img_textBox4.png
```

## Banco de dados

A aplicação utiliza um banco de dados SQLite chamado:

```text
Estoque.db
```

A conexão é realizada utilizando `pyodbc` e o driver ODBC do SQLite:

```python
dados_conexao = "Driver={SQLite3}; Database=Estoque.db"

conexao = pyodbc.connect(dados_conexao)
cursor = conexao.cursor()
```

O banco possui uma tabela denominada `Estoque`, utilizada para armazenar os insumos.

A estrutura esperada da tabela é:

| Campo | Descrição |
|---|---|
| ID | Identificador do registro |
| Produto | Nome do insumo |
| Quantidade | Quantidade disponível |
| DataValidade | Data de validade do insumo |
| Lote | Número do lote |

## Operações disponíveis

### Adicionar insumo

A função `adicionar_insumo()` obtém os valores preenchidos na interface gráfica e adiciona um novo registro à tabela `Estoque`.

São utilizados os campos:

```text
Nome do Insumo
Data de Validade
Lote
Quantidade
```

Após a operação, uma mensagem de confirmação é exibida na interface.

### Deletar insumo

A função `deletar_insumo()` remove do banco de dados os registros correspondentes ao nome do produto informado.

Antes da exclusão, é realizada uma validação básica do nome informado.

### Consumir insumo

A função `consumir_insumo()` registra o consumo de determinado produto.

A quantidade informada pelo usuário é subtraída da quantidade atualmente armazenada:

```sql
UPDATE Estoque
SET Quantidade = Quantidade - quantidade
WHERE Produto = produto AND Lote = lote
```

O nome do produto e o lote são utilizados para identificar o registro que deverá ser atualizado.

### Visualizar insumo

A função `visualizar_insumo()` pesquisa um produto no banco de dados e apresenta os registros encontrados na caixa de texto da interface.

Para cada registro são apresentadas informações como:

```text
Produto
Quantidade
Validade
Lote
```

## Interface gráfica

A interface foi desenvolvida utilizando a biblioteca **Tkinter**.

Ela possui campos para preenchimento das informações dos insumos e botões para execução das quatro operações principais:

```text
Adicionar
Consumir
Deletar
Visualizar
```

Os elementos visuais da aplicação, como fundo, botões, caixas de texto e ícone, estão armazenados no diretório `janela/`.

A janela possui dimensão fixa de:

```text
711 x 646
```

e não pode ser redimensionada pelo usuário.

## Instalação

### 1. Clone ou baixe o projeto

Entre no diretório do projeto:

```bash
cd controle-estoque
```

### 2. Crie um ambiente virtual

No Linux:

```bash
python3 -m venv .venv
```

Ative o ambiente:

```bash
source .venv/bin/activate
```

### 3. Instale as dependências Python

Instale o `pyodbc`:

```bash
pip install pyodbc
```

Ou, caso exista um arquivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

## Configuração no Linux Mint

No Linux Mint, o suporte ao Tkinter pode ser instalado através do gerenciador de pacotes:

```bash
sudo apt update
sudo apt install python3-tk
```

Para utilizar SQLite através de ODBC, instale também:

```bash
sudo apt install unixodbc unixodbc-dev libsqliteodbc
```

Após a instalação, os drivers ODBC registrados podem ser consultados com:

```bash
odbcinst -q -d
```

O driver SQLite utilizado pelo projeto deverá aparecer como:

```text
[SQLite3]
```

Também é possível verificar pelo Python:

```python
import pyodbc

print(pyodbc.drivers())
```

Um resultado esperado é semelhante a:

```text
['SQLite', 'SQLite3']
```

## requirements.txt

A dependência externa utilizada diretamente pelo código Python é:

```text
pyodbc
```

O Tkinter não precisa ser incluído no `requirements.txt`, pois faz parte da biblioteca padrão do Python. Em distribuições Linux, entretanto, seu pacote de suporte pode precisar ser instalado separadamente.

## Executando o projeto

Com o ambiente virtual ativado, execute:

```bash
python3 controle_estoque.py
```

A janela principal do sistema será aberta e permitirá realizar as operações de controle de estoque.

## Fluxo básico de utilização

1. Preencha o nome do insumo.
2. Informe a data de validade.
3. Informe o lote.
4. Informe a quantidade.
5. Escolha uma das operações disponíveis.
6. O resultado da operação será apresentado na caixa de mensagens da interface.

Para visualizar ou excluir um produto, nem todos os campos precisam necessariamente ser preenchidos, pois cada operação utiliza apenas as informações necessárias para sua execução.

## Encerramento da aplicação

Ao fechar a janela, o loop principal do Tkinter é encerrado:

```python
window.mainloop()
```

Posteriormente, o cursor e a conexão com o banco de dados são fechados:

```python
cursor.close()
conexao.close()
```

## Autor

Projeto desenvolvido para fins de estudo de Python, interface gráfica, banco de dados SQLite e utilização de ODBC.
