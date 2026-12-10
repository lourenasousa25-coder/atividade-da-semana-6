# Dossiê de Análise - IFBank (Módulo Pix)

## 1. Diagrama de Casos de Uso
![Diagrama de Casos de Uso](./diagrama-casos-de-uso.png)

## 2. Descrição Textual: Realizar Pix
- **Pré-condições:**
  1. O `Cliente` está autenticado (`Autenticar Usuário`) e com a sessão ativa na aplicação.
  2. O `Cliente` possui conta ativa no IFBank.
- **Fluxo Principal:**
  1. O `Cliente` acede à Área do Pix e seleciona a opção de transferir.
  2. O sistema solicita a chave Pix de destino.
  3. O `Cliente` informa a chave Pix e confirma.
  4. O sistema consulta a chave no `Sistema BACEN` e exibe os dados do destinatário.
  5. O `Cliente` digita o valor da transferência e confirma.
  6. O sistema verifica o saldo na `Conta`, debita o valor, regista a `Transacao` no extrato e exibe o comprovante no ecrã.
- **Fluxos de Exceção:**
  - **[FE-01] Chave Pix Inválida ou Inexistente:** No passo 4, se o `Sistema BACEN` não validar a chave, o sistema exibe mensagem de erro e retorna para o passo 2.
  - **[FE-02] Saldo Insuficiente:** No passo 6, se o saldo da `Conta` for menor que o valor informado, o sistema cancela o débito e informa que não há saldo suficiente.

## 3. Diagrama de Sequência
![Diagrama de Sequência](./diagrama-sequencia.png)

## 4. Diagrama de Classes
![Diagrama de Classes](./diagrama-classes.png)
