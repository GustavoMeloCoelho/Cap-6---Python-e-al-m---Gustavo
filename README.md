# Projeto Agronegócio: Sistema de Controle de Perdas na Colheita

Este projeto implementa um sistema de console para monitorar e calcular as perdas na colheita mecanizada de cana-de-açúcar.

## Funcionalidades

* **Interface de menu** para interação com o usuário.
* **Cadastro de colheitas** com validação de dados de entrada.
* **Listagem de colheitas** registradas.
* **Cálculo de perdas** em toneladas e percentual.
* **Persistência de dados** com integração a um banco de dados Oracle.

## Pré-requisitos para Execução

Para executar este projeto, os seguintes componentes são necessários:

1.  **Python 3.x**
2.  **Oracle Instant Client:** O cliente Oracle deve estar instalado e seu caminho configurado na variável de ambiente `PATH` do sistema.
3.  **Biblioteca `oracledb`:** Instale a biblioteca Python com o comando:
    ```sh
    pip install oracledb
    ```

## Configuração do Banco de Dados

**Importante:** Antes de executar o programa, é necessário configurar as credenciais de acesso ao banco de dados Oracle.

Abra o arquivo `main.py` e altere as seguintes variáveis no topo do arquivo com suas informações:

```python
DB_USER = "SEU_RM_AQUI"
DB_PASSWORD = "SUA_SENHA_AQUI"
DB_DSN = "SEU_DSN_DA_FIAP_AQUI" 