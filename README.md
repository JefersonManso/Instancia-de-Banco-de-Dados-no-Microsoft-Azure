# Configuração de Instância de Banco de Dados no Microsoft Azure

Este guia descreve o passo a passo para criar e configurar uma instância de Banco de Dados na plataforma **Microsoft Azure**.

---

## 1. Pré-requisitos
- Conta ativa no [Microsoft Azure](https://portal.azure.com/).
- Assinatura válida (Subscription).
- Permissões de administrador para criar recursos.

---

## 2. Criar um Banco de Dados no Azure
1. Acesse o **Portal do Azure**.  
   ![Portal do Azure](imagens/img01.png)

2. No menu lateral, clique em **Criar um recurso**.  
   ![Criar Recurso](imagens/img02.png)

3. Procure por **Banco de Dados SQL** e selecione **Criar**.  
   ![Print Criar Banco](imagens/img03.png)

4. Clique em criar:  
   ![Criar Banco de dados](imagens/img04.png)

5. Preencha os campos obrigatórios:  
   ![Print Configuração Banco](imagens/img05.png)

6. Selecionar Servidor:  
   ![Seleção do servidor](imagens/img06.png)

7. Nomear o Servidor:  
   ![Nomeando do servidor](imagens/img07.png)

8. Servidor criado:  
   ![Servidor criado](imagens/img08.png)

9. Redundância do Armazenamento de backup:  
   ![Armazenamento](imagens/img09.png)

10. Custo Mensal:  
   ![Custo](imagens/img10.png)


---

## 3. Configuração de Preço e Performance
1. Na aba **Compute + Storage**, escolha a camada de desempenho (DTU ou vCore).  
   ![Print Performance](imagens/img11.png)

---

## 4. Configurar Regras de Firewall
1. Acesse o recurso criado (Banco de Dados SQL).
2. No menu lateral, clique em **Configurações do Firewall e rede virtual**.  
   ![Print Firewall](imagens/img12.png)

---

## 5. Conectar ao Banco de Dados
Exemplo de **string de conexão (C# - ADO.NET)**:
```csharp
Server=tcp:nomedoservidor.database.windows.net,1433;
Initial Catalog=nomedobanco;
Persist Security Info=False;
User ID=usuario_admin;
Password=sua_senha;
MultipleActiveResultSets=False;
Encrypt=True;
TrustServerCertificate=False;
Connection Timeout=30;

```