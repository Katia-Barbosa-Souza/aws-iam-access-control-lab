# 🔐 AWS IAM Lab — Controle de Acesso na Nuvem

Projeto prático desenvolvido para compreender como o **AWS Identity and Access Management (IAM)** controla o acesso de usuários e grupos aos recursos da AWS.

Neste laboratório foram criados usuários, grupos e políticas de acesso aplicando o princípio de **Least Privilege (menor privilégio)**, garantindo que cada usuário tenha apenas as permissões necessárias para executar suas atividades.

---

# 🧠 Conceitos explorados

- IAM Users
- IAM Groups
- IAM Policies
- Managed Policies
- Inline Policies
- Least Privilege
- Controle de acesso em EC2 e S3
- Política de senha da conta

---

# 🏗 Arquitetura do laboratório

O ambiente foi estruturado com três usuários e três grupos, cada um com permissões específicas.

![Arquitetura do Lab](diagrama_do_lab.png)

| Usuário | Grupo | Permissão |
|------|------|------|
user-1 | S3-Support | leitura no S3 |
user-2 | EC2-Support | leitura no EC2 |
user-3 | EC2-Admin | gerenciamento EC2 |

---

# 🔒 Política de senha da conta

Foi configurada uma política de senha para aumentar a segurança da conta AWS.

![Política de Senha]politica_de_senhas.png)

Configurações aplicadas:

- mínimo de **10 caracteres**
- letras **maiúsculas e minúsculas**
- **números**
- **caracteres especiais**
- expiração de senha em **90 dias**
- histórico de senhas

Essa política protege a conta contra ataques de força bruta.

---

# 👥 Grupos IAM criados

Foram criados três grupos para facilitar o gerenciamento de permissões.

![Grupos IAM](grupo_de_usuarios.png)

Grupos:

- EC2-Admin
- EC2-Support
- S3-Support

Cada grupo possui políticas diferentes.

---

# 🗂 Grupo S3-Support

Grupo responsável por acessar dados armazenados no S3 apenas em modo leitura.

![S3 Support](S3-support.png)

Política utilizada: AmazonS3ReadOnlyAccess

Permissões:

- listar buckets
- visualizar objetos

---

# 💻 Grupo EC2-Support

Grupo responsável apenas por visualizar recursos EC2.

![EC2 Support](EC2-support.png)

Política utilizada: AmazonEC2ReadOnlyAccess


Permissões:

- visualizar instâncias
- visualizar métricas
- visualizar detalhes

Não permite iniciar ou parar instâncias.

---

# ⚙ Grupo EC2-Admin

Grupo com permissões administrativas sobre instâncias EC2.

![EC2 Admin](EC2-admin.png)

Foi criada uma **policy inline personalizada** com as seguintes permissões:
* ec2:Describe
* ec2:StartInstances
* ec2:StopInstances


---

# 🧪 Testes de acesso

## user-1 acessando o S3

O usuário consegue visualizar o bucket S3 conforme permitido pela política.

![User 1](user-1.png)

---

## user-2 bloqueado ao tentar parar instância

O usuário possui apenas acesso de leitura ao EC2.

Ao tentar parar uma instância ocorre erro de autorização.

![User 2](user-2.png)

---

## user-3 administrando EC2

O usuário administrador consegue interromper a instância com sucesso.

![User 3](images/user-3.png)

---

# 📚 Principais aprendizados

Durante este laboratório foi possível compreender:

- como o IAM controla o acesso aos serviços da AWS
- a importância de usar **grupos para gerenciamento de permissões**
- aplicação do princípio de **Least Privilege**
- diferença entre **políticas gerenciadas e políticas inline**
- validação prática de permissões de acesso

---

# ☁ Tecnologias utilizadas

- Amazon Web Services (AWS)
- IAM
- EC2
- S3

---

# 👩‍💻 Autoria

### 👩‍💻 Desenvolvido por:
**Katia Barbosa** omo parte dos estudos em **Cloud Computing e Segurança na AWS**. 
* [LinkedIn](https://www.linkedin.com/in/katiabarbosasouza/) 

*Projeto desenvolvido durante o programa **Escola da Nuvem***
