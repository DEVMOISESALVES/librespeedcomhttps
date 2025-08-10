# Projeto Teste de Velocidade baseado no LibreSpeed com suporte a https
Projeto: Servidor de Teste de Velocidade com Arquitetura Segura em Docker
Implantação de uma aplicação web (LibreSpeed) utilizando Docker Compose, com uma arquitetura de Reverse Proxy para segurança HTTPS e uma solução de rede avançada para contornar limitações de CGNAT através de IPv6.

🎯 **Objetivo do Projeto**
O objetivo deste projeto foi implantar uma aplicação de ponta a ponta, simulando um ambiente de produção real. O desafio consistiu em garantir que um serviço, hospedado numa rede doméstica restritiva, ficasse publicamente acessível de forma segura, profissional e resiliente.

✨ **Competências Demonstradas**
Arquitetura de Microserviços: Orquestração de uma stack multi-container (Nginx Proxy Manager, LibreSpeed, DuckDNS) com Docker Compose.

Segurança de Aplicações Web: Implementação de um Reverse Proxy para centralizar a segurança e automatização da obtenção e renovação de certificados SSL/TLS com Let's Encrypt, garantindo conectividade HTTPS.

Redes Avançadas: Diagnóstico de limitações de rede (CGNAT) e implementação de uma solução funcional utilizando endereçamento e mapeamento de portas IPv6.

Gestão de Firewall: Configuração de regras em firewalld para permitir tráfego externo de forma segura para os serviços necessários (HTTP/HTTPS e painel de administração).

Resolução de Problemas (Troubleshooting): Utilização de um fluxo de diagnóstico metódico (docker logs, curl, ss) para identificar e resolver problemas complexos de conectividade e configuração em múltiplas camadas (aplicação, contêiner, rede).

🛠️ **Tecnologias Utilizadas**
Docker & Docker Compose

Nginx Proxy Manager (Reverse Proxy)

Let's Encrypt (Certificados SSL/TLS)

LibreSpeed (Aplicação de Speed Test)

DuckDNS (Serviço de DDNS)

Linux (BigLinux Host, AlmaLinux Container)

firewalld

IPv6

🚀 **O Desafio: Acesso Externo e Segurança**
A maior dificuldade do projeto foi dupla:

Conectividade: A rede do host opera sob um CGNAT, tornando o endereço IPv4 inacessível externamente. A solução foi construir toda a stack de conectividade utilizando IPv6, desde o apontamento de DNS (DuckDNS) até ao mapeamento explícito de portas no Docker Compose ([::]:...).

Segurança: Expor uma aplicação diretamente à internet não é uma boa prática. A solução foi implementar o Nginx Proxy Manager como um Reverse Proxy. Ele atua como o único ponto de entrada, centralizando o tráfego nas portas padrão (80/443), gerindo o tráfego HTTPS e encaminhando os pedidos para os serviços internos, que permanecem seguros e isolados na rede privada do Docker.

🕵️ **O Processo de Depuração (Troubleshooting)**
Um erro de ERR_CONNECTION_RESET durante a configuração inicial desencadeou um processo de depuração completo:

A análise dos logs do contêiner LibreSpeed (docker logs meu_speedtest) revelou que a aplicação, por design da imagem, alterava a sua porta de escuta interna de 80 para 8080.

A solução foi corrigir o Forward Port no Nginx Proxy Manager para 8080, alinhando a configuração da infraestrutura com o comportamento real da aplicação. Este processo validou a importância da análise de logs como ferramenta primária de diagnóstico.

📄 **Configuração Final** (docker-compose.yml)
YAML

services:
  # O Reverse Proxy que gere o HTTPS
  proxy:
    image: 'jc21/nginx-proxy-manager:latest'
    container_name: npm_proxy
    restart: unless-stopped
    ports:
      - '[::]:80:80'
      - '[::]:443:443'
      - '81:81'
    volumes:
      - npm_data:/data
      - letsencrypt:/etc/letsencrypt
    networks:
      - minha_rede_app

  # O serviço de Speed Test (sem porta exposta publicamente)
  librespeed:
    image: ghcr.io/librespeed/speedtest:latest
    container_name: meu_speedtest
    environment:
      - TZ=America/Sao_Paulo
      - SHOW_IP=true
    restart: unless-stopped
    networks:
      - minha_rede_app

  # O serviço de atualização de DNS Dinâmico
  duckdns:
    image: lscr.io/linuxserver/duckdns:latest
    container_name: duckdns_updater
    environment:
      - SUBDOMAINS=seu-subdominio-aqui
      - TOKEN=seu-token-aqui
      - LOG_FILE=false
    restart: unless-stopped

networks:
  minha_rede_app:

volumes:
  npm_data:
  letsencrypt:


✅ **Resultado Final**
Um servidor de teste de velocidade totalmente funcional, implantado via Docker Compose, acessível globalmente de forma segura com HTTPS através de um nome de domínio, e resiliente a mudanças de IP.

<img width="1901" height="697" alt="image" src="https://github.com/user-attachments/assets/03452bef-edcd-4eee-b30e-34342e9d3e16" />
