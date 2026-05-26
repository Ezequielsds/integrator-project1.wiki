# DIA 3 - Data: 19/05/2026

# 16 Objetivo do dia

O terceiro dia do projeto foi focado na implementação dos serviços centrais da infraestrutura, incluindo:

- instalação do Windows Server;
- configuração dos serviços de rede corporativos;
- preparação do servidor Linux de aplicação;
- reorganização da conectividade da rede;
- correção de falhas no ambiente de infraestrutura.

---

# 17 Problemas iniciais de conectividade

No início das atividades, foi realizada uma tentativa de conectar o servidor Linux Firewall à internet.

Durante esse processo, foi identificado comportamento inadequado no roteador da infraestrutura, impedindo a continuidade da configuração do firewall naquele momento.

Como medida corretiva, optou-se por:

- interromper temporariamente a configuração do Linux Firewall;
- priorizar os demais servidores;
- realizar reset completo do roteador.

Após o reset, o roteador voltou a operar normalmente.

---

# 18 Reorganização temporária da infraestrutura

Com o roteador funcionando novamente, foi realizada uma reorganização provisória da rede para continuidade das instalações.

### Equipamentos conectados

- servidor Windows Server;
- servidor Linux Debian de aplicação (Tomcat + MySQL).

Essa abordagem permitiu continuidade do projeto enquanto o firewall permanecia pendente de reconfiguração.

---

# 19 Instalação do Windows Server 2025

Foi iniciada e concluída com sucesso a instalação do sistema operacional Windows Server 2025 no servidor destinado à infraestrutura Microsoft.

Após a instalação base, iniciou-se imediatamente a configuração dos serviços de rede corporativos.

> Aqui é recomendado inserir a imagem da instalação do Windows Server.

---

# 20 Configuração dos serviços do Windows Server

No Windows Server foram instalados e configurados os seguintes serviços:

- Active Directory Domain Services (AD DS);
- DNS Server;
- DHCP Server.

Esses serviços são fundamentais para gerenciamento centralizado da infraestrutura.

### Active Directory

Responsável por:

- gerenciamento centralizado de usuários;
- autenticação de rede;
- estrutura de domínio corporativo;
- controle administrativo da infraestrutura.

### DNS

Responsável por:

- resolução de nomes internos;
- localização de serviços da rede;
- integração com Active Directory.

### DHCP

Responsável por:

- distribuição automática de endereços IP;
- definição de gateway;
- configuração automática de DNS nos clientes.

---

# 21 Configuração de rede do Windows Server

| Parâmetro | Valor |
|---|---|
| IP do servidor | 192.168.0.10 |
| Gateway padrão | 192.168.0.1 |
| DNS principal | 192.168.0.10 |

---

# 22 Configuração do escopo DHCP

Foi criado e configurado o escopo DHCP do ambiente.

| Parâmetro | Valor |
|---|---|
| IP inicial | 192.168.0.50 |
| IP final | 192.168.0.200 |
| Gateway padrão | 192.168.0.1 |
| DNS distribuído | 192.168.0.10 |

### Faixa de distribuição

```text
192.168.0.100 → 192.168.0.200