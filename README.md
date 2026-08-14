Laboratório de Infraestrutura Linux

Laboratório prático desenvolvido para simular a configuração e administração básica de um servidor Linux em ambiente virtualizado.

O objetivo é praticar conceitos fundamentais de Infraestrutura de TI, Administração de Servidores, Redes, Segurança e Serviços de Rede.

🖥️ Ambiente
Sistema Operacional: Ubuntu Server
Virtualização: VirtualBox
Acesso remoto: SSH
Cliente SSH: PuTTY
Web Server: Nginx
Firewall: UFW
Rede: IPv4 com IP fixo
🏗️ Estrutura do laboratório
┌──────────────────────────┐
│       Windows Host       │
│                          │
│        PuTTY             │
└────────────┬─────────────┘
             │ SSH
             │
             ▼
┌──────────────────────────┐
│      Ubuntu Server       │
│       VirtualBox VM      │
│                          │
│  IP Fixo                 │
│  SSH                     │
│  UFW                     │
│  Nginx                   │
└────────────┬─────────────┘
             │ HTTP
             ▼
┌──────────────────────────┐
│       Navegador Web      │
│     Página hospedada     │
│       pelo Nginx         │
└──────────────────────────┘
⚙️ Configurações realizadas
1. Configuração de IP fixo

Foi configurado um endereço IPv4 estático para permitir que o servidor fosse acessado de forma consistente dentro da rede.

Verificação:

ip addr

Também foram utilizados comandos para verificar informações de rede:

ip route
ping 8.8.8.8
2. Configuração do SSH

O serviço SSH foi configurado para permitir administração remota do servidor.

Verificação do serviço:

sudo systemctl status ssh

Acesso realizado através do PuTTY a partir do Windows.

Exemplo:

ssh usuario@IP_DO_SERVIDOR
3. Gerenciamento de usuários

Foram criados usuários para simular diferentes contas de administração e suporte.

Exemplo:

sudo adduser suporte

Criação de grupo:

sudo groupadd infra

Adicionando usuário ao grupo:

sudo usermod -aG infra suporte

Também foram praticados conceitos de permissões e privilégios administrativos.

4. Configuração do firewall

Foi utilizado o UFW (Uncomplicated Firewall) para controlar o tráfego de entrada.

Instalação:

sudo apt install ufw

Permissão para SSH:

sudo ufw allow 22/tcp

Ativação:

sudo ufw enable

Verificação:

sudo ufw status

O objetivo foi permitir somente os serviços necessários para o laboratório.

5. Instalação do Nginx

O Nginx foi instalado para simular um servidor web.

sudo apt update
sudo apt install nginx

Verificação:

sudo systemctl status nginx

Após a instalação, o servidor pode ser acessado pelo navegador através do endereço IP da VM:

http://IP_DO_SERVIDOR
6. Criação de página web

A página padrão do Nginx foi modificada para criar uma página simples do laboratório.

Arquivo:

/var/www/html/index.html

Exemplo:

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Laboratório Linux</title>
</head>
<body>
    <h1>Servidor Linux - Laboratório</h1>
    <p>SSH + UFW + Nginx configurados</p>
</body>
</html>
📊 Monitoramento e diagnóstico

Foram utilizados comandos básicos para acompanhar o estado do servidor.

CPU e processos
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
🔐 Conceitos de segurança praticados

Durante o laboratório foram praticados:

Acesso remoto através de SSH
Controle de usuários
Grupos e permissões
Privilégios administrativos
Firewall
Restrição de portas
Administração remota
Verificação de serviços