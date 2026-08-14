# 🐧 Laboratório de Infraestrutura Linux

Laboratório prático desenvolvido para simular a configuração, administração e aplicação de medidas básicas de segurança em um servidor Linux em ambiente virtualizado.

O objetivo deste projeto é praticar conceitos fundamentais de **Infraestrutura de TI, Administração de Servidores, Redes, Segurança e Serviços de Rede**.

---

## 🖥️ Ambiente

- **Sistema Operacional:** Ubuntu Server
- **Virtualização:** VirtualBox
- **Sistema Host:** Windows
- **Acesso remoto:** SSH
- **Cliente SSH:** PuTTY
- **Servidor Web:** Nginx
- **Firewall:** UFW
- **Proteção contra força bruta:** Fail2Ban
- **Rede:** IPv4 com IP fixo

---

## 🏗️ Estrutura do laboratório

```text
┌──────────────────────────┐
│      Windows Host        │
│                          │
│         PuTTY            │
└────────────┬─────────────┘
             │
             │ SSH :221
             │
             ▼
┌──────────────────────────┐
│      Ubuntu Server       │
│       VirtualBox VM      │
│                          │
│  IP Fixo                 │
│  SSH                     │
│  UFW                     │
│  Fail2Ban                │
│  Nginx                   │
└────────────┬─────────────┘
             │
             │ HTTP :80
             ▼
┌──────────────────────────┐
│      Navegador Web       │
│                          │
│ Página hospedada         │
│ pelo Nginx               │
└──────────────────────────┘

⚙️ Configurações realizadas
1. Configuração de IP fixo
Foi configurado um endereço IPv4 estático para permitir que o servidor fosse acessado de forma consistente dentro da rede.

Verificação das interfaces de rede:
ip addr

Verificação da tabela de rotas:
ip route

Teste de conectividade:
ping 8.8.8.8

2. Configuração do SSH
O serviço SSH foi configurado para permitir a administração remota do servidor.

Verificação do serviço:
sudo systemctl status ssh
O servidor passou a ser administrado remotamente através do PuTTY.

Exemplo de conexão:
ssh -p 221 usuario@IP_DO_SERVIDOR

🔐 Hardening do SSH
Como parte do laboratório, foram implementadas algumas medidas básicas de segurança para o acesso SSH.
3. Alteração da porta SSH
A porta padrão do SSH (22) foi alterada para a porta 221.
Essa alteração pode reduzir a exposição a varreduras e ataques automatizados direcionados à porta padrão do SSH.
A alteração da porta não substitui outras medidas de segurança, como autenticação por chave, firewall e proteção contra força bruta.

Arquivo de configuração:
sudo nano /etc/ssh/sshd_config

Configuração:
Port 221

Após a alteração, o serviço foi reiniciado:
sudo systemctl restart ssh

Verificação da porta utilizada:
sudo ss -tlnp | grep ssh

4. Autenticação por chave SSH
Também foi configurada autenticação utilizando chave SSH, adicionando uma camada adicional de segurança ao acesso remoto.

A chave pública foi configurada no arquivo:
~/.ssh/authorized_keys
A autenticação por chave permite realizar o acesso ao servidor sem depender exclusivamente de uma senha.
⚠️ A chave privada nunca deve ser publicada no GitHub.

👥 Gerenciamento de usuários
5. Criação de usuários e grupos
Foram criados usuários para simular diferentes perfis de acesso dentro do ambiente.

Exemplo:
sudo adduser suporte

Criação de grupo:
sudo groupadd infra

Adicionando usuário ao grupo:
sudo usermod -aG infra suporte

Também foram praticados conceitos relacionados a:
Usuários
Grupos
Permissões
Privilégios administrativos
sudo

🔥 Firewall
6. Configuração do UFW
Foi utilizado o UFW (Uncomplicated Firewall) para controlar o tráfego de entrada no servidor.

Instalação:
sudo apt update
sudo apt install ufw

Permissão para a porta SSH:
sudo ufw allow 221/tcp

Permissão para HTTP:
sudo ufw allow 80/tcp

Ativação do firewall:
sudo ufw enable

Verificação das regras:
sudo ufw status
O objetivo foi permitir somente os serviços necessários para o laboratório.

🛡️ Fail2Ban
7. Proteção contra tentativas de força bruta
Foi instalado e configurado o Fail2Ban para auxiliar na proteção contra múltiplas tentativas de autenticação.

Instalação:
sudo apt update
sudo apt install fail2ban

Verificação do serviço:
sudo systemctl status fail2ban

Verificação da proteção do SSH:
sudo fail2ban-client status sshd
O Fail2Ban monitora tentativas de autenticação suspeitas e pode bloquear temporariamente endereços IP que apresentem comportamento de força bruta.

🌐 Nginx
8. Instalação do servidor Web
O Nginx foi instalado para simular um servidor web dentro do laboratório.

Instalação:
sudo apt update
sudo apt install nginx

Verificação:
sudo systemctl status nginx

Após a instalação, o servidor pode ser acessado pelo navegador através do endereço IP da VM:
http://IP_DO_SERVIDOR

9. Criação de página Web
A página padrão do Nginx foi modificada para criar uma página personalizada para o laboratório.

Arquivo:
/var/www/html/index.html

Exemplo:

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Laboratório Linux</title>
</head>
<body>

    <h1>Servidor Linux - Laboratório </h1>
    <p>SSH + UFW + Fail2Ban + Nginx</p>

</body>
</html>

📊 Monitoramento e diagnóstico
Foram utilizados comandos básicos para acompanhar o estado do servidor.
CPU e processos:
top
Memória
free -h
Armazenamento
df -h
Informações do sistema
hostnamectl
Interfaces de rede
ip addr
Rotas
ip route
Serviços com falha
systemctl --failed

🔒 Camadas de segurança

O servidor utiliza diferentes camadas de proteção:

                    REDE
                      │
                      ▼
              ┌───────────────┐
              │      UFW      │
              │    Firewall   │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │    Fail2Ban   │
              │   Anti-Brute  │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │   SSH : 221   │
              │               │
              │  Chave SSH    │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ Ubuntu Server │
              │               │
              │    Nginx      │
              └───────────────┘

🎯 Objetivos de aprendizagem

Com este laboratório, busquei desenvolver experiência prática em:

Administração Linux
Redes TCP/IP
SSH
Autenticação por chave
Gerenciamento de usuários
Grupos e permissões
Firewall
Hardening básico
Fail2Ban
Servidores Web
Nginx
Virtualização
Troubleshooting
Monitoramento
Administração remota
