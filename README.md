# **Sistema de Controle**

Este software foi desenvolvido para ajudar a ter o controle das operações de uma empresa de forma mais simples, centralizada e eficaz.

## **Funcionalidades Principais**

### Contagem
* **`Contagem Bebidas`**: Permite o usuário contar o estoque de bebidas e enviar a quantidade contada por meio de um arquivo csv.

* **`Contagem Doces`**: Também permite o usuário contar o estoque de doces e enviar a quantidade contada por um arquivo csv.

* **`Contagem Geladeiras`**: Permite que o usuário conte o estoque de equipamentos e envie a contagem por meio de um arquivo csv.

* **`Contagem Datas`**: Possibilita o usuário contar o todas as datas de todos os pallets do estoque, e depois enviar um arquivo csv com a contagem.


### Relatório Entrada
* **`Preencher Relatório`**: Permite que o usuário preencha um relatório das carretas que chegam no depósito, com base no arquivo xml da nota fiscal.

* **`Visualizar Relatório`**: Possibilita que o usuário visualize os relatórios de entrada já preenchidos e enviados.


### Relatório de Datas
* **`Visualizar Relatório`**: Permite que o usuário visualize os 20 produtos com data curta e suas quantidades.

### Trocas
* **`Adicionar`**: Permite o usuário adicionar uma troca.

* **`Excluir`**: Posibilita que o usuário exclua uma troca previamente já adicionada.

* **`Visualizar`**: Permite que o usuário veja as trocas disponíveis. Ele pode copiar essas trocas para uma planilha, diretamente do site, ou marcar como concluído.


## **Estrutura do Arquivo CSV**

### Contagem Estoque
* **`codigo`**: Armazena o Código do Produto.
* **`nome`**: Armazena o Nome do Produto.
* **`quantidade`**: Contém a quantidade contada pelo usuário.

### Contagem Doces
* **`codigo`**: Armazena o Código do Produto.
* **`nome`**: Armazena o Nome do Produto.
* **`quantidade`**: Contém a quantidade contada pelo usuário.

### Contagem Geladeiras
* **`codigo`**: Contém o código do equipamento.
* **`quantidade`**: Nesse caso só 1 (um equipamento por código).

### Contagem Datas
* **`id`**: Armazena o id do pallet.
* **`rua`**: A rua em que o pallet está.
* **`bloco`**: O bloco em que o pallet está.
* **`coluna`**: A coluna do pallet.
* **`nivel`**: O nível em que se encontra o pallet.
* **`codigo_produto`**: O código do produto que está armazenado no pallet.
* **`nome`**: O nome do produto.
* **`data_fabricacao`**: A data de fabricação.
* **`data_validade`**: A data da validade.


## **Tecnologias Utilizadas**

- **`Python 3.11.4+`**
- **`HTML5 e CSS3`**
- **`SQLite3 3.45.3+`**

## **Framework Utilizado**

- **`Flask`**

## **Banco de Dados**

- **`app.db`**: É o banco de dados principal, contém todas as tabelas.


## **Estrutura do Projeto**

```
|
├── archives/
|   ├── exports/
|   |   ├── contagem_datas/
|   |   ├── contagem_estoque/
|   |   ├── contagem_estoque_doces/
|   |   ├── contagem_geladeiras/
|   ├── imports/
│  
├── constants/
|   ├── __init__.py
|   ├── bancos_dados.py
|   ├── layout_estoque.py
|   ├── lista_produtos.py
|   ├── paths.py
|
├── database/
|   ├── __init__.py
|   ├── app.db
│   ├── banco_dados_principal.py
│   ├── tabela_contagens_datas_temporarias.py
│   ├── tabela_contagens_datas.py
│   ├── tabela_contagens_temporarias.py
│   ├── tabela_contagens.py
│   ├── tabela_relatorios_entradas_temporarios.py
│   ├── tabela_relatorios_entradas.py
│   ├── tabela_trocas.py
│   ├── tabela_usuarios.py
|
├── models/
|   ├── __init__.py
|   ├── contagem_temporaria.py
|   ├── contagens_datas_temporaria.py
|   ├── contagens_datas.py
|   ├── contagens.
│   ├── relatorios_entradas_temporarios.py
│   ├── relatorios_entradas.py
│   ├── trocas.py
|   ├── usuarios.py   
|
├── routes/
|   ├── __init__.py
|   ├── cadastro.py
|   ├── contagem.py
|   ├── homepage.py
|   ├── login.py
|   ├── relatorio_datas.py
|   ├── relatorio_entrada.py
|   ├── selecionar_contagem.py
|
├── scripts/
|   ├── __init__.py
|   ├── gerador_pdf.py
|   ├── ler_arquivo_xml.py
|   ├── salvar_arquivo_contagem_bebidas.py
|   ├── salvar_arquivo_contagem_datas.py
|   ├── salvar_arquivo_contagem_doces.py
|   ├── salvar_arquivo_contagem_geladeiras.py
|   ├── salvar_relatorio_entrada.py
|
├── services/
|   ├── __init__.py
|   ├── contagem_datas.py
|   ├── relatorio_entrada.py
│   
├── static/
|   ├── css/
|   |   ├── contagem/
|   |   |   ├── contagem_bebidas.css
|   |   |   ├── contagem_datas.css
|   |   |   ├── contagem_doces.css
|   |   |   ├── contagem_geladeira.css
|   |   |   ├── selecionar_contagem.css
|   |   |
|   |   ├── relatorio_datas/
|   |   |   ├── relatorio_datas.css
|   |   |
|   |   ├── relatorio_entrada/
|   |   |   ├── preencher_relatorio_entrada.css
|   |   |   ├── relatorio_entrada.css
|   |   |   ├── visualizar_relatorio_entrada.css
|   |   |
|   |   ├── troca/
|   |   |   ├── adicionar_troca.css
|   |   |   ├── excluir_troca.css
|   |   |   ├── troca.css
|   |   |   ├── visualizar_trocas.css
|   |   |
|   |   ├── cadastro.css
|   |   ├── homepage.css
|   |   ├── login.css
|   |   ├── salvar_contagem.css
|   |   ├── selecionar_contagem.css
|   |
|   ├── images/
|   |   ├── cabeçalho.png
|   |   ├── logo_dbcambui_1.png
|   |   ├── logo_dbcambui_2.png
|   |   ├── logout_icon.png
|
├── templates/
|   ├── contagem/
|   |   ├── contagem_bebidas.html
|   |   ├── contagem_datas.html
|   |   ├── contagem_doces.html
|   |   ├── contagem_geladeiras.html
|   |   ├── selecionar_contagem.html
|   |
|   ├── relatorio_datas/
|   |   ├── relatorio_datas.html
|   |
|   ├── relatorio_entrada/
|   |   ├── preencher_relatorio_entrada.html
|   |   ├── relatorio_entrada.html
|   |   ├── visualizar_relatorio_entrada.html
|   |
|   ├── troca/
|   |   ├── adicionar_troca.html
|   |   ├── excluir_troca.html
|   |   ├── troca.html
|   |   ├── visualizar_trocas.html
|   |
|   ├── cadastro.html
|   ├── homepage.html
|   ├── login.html
|   ├── salvar_contagem.html
|   ├── selecionar_contagem.html
|   |
│   ├── validadores/
|   │   ├── __init__.py
|   │   ├── validar_cadastro.py
|   │   ├── validar_login.py
│   
├── .gitignore
├── app.py
├── README.md
├── requeriments.txt
```

## **Como Executar**


1. Execute o `app.py`.
```bash
python app.py
```

## **Autoria**
- Lucas Pereira Silva Mello
