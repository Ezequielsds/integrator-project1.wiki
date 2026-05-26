# DIA 2 - Data: 18/05/2026

# 4. Atividades realizadas

## 4.1 Objetivo do dia

O segundo dia do projeto foi dedicado à continuidade da preparação da infraestrutura, incluindo:

- organização dos equipamentos;
- preparação dos notebooks de desenvolvimento;
- continuidade da configuração do servidor Linux Firewall;
- correção de falhas identificadas no ambiente Linux;
- preparação do ambiente para Windows Server e servidor de aplicação.

---

## 4.2 Organização inicial dos equipamentos

O dia foi iniciado com a reorganização e separação dos equipamentos necessários para continuidade do projeto.

Os dispositivos foram preparados conforme a função de cada equipamento dentro da infraestrutura da empresa **Synccode**, responsável pelo suporte ao sistema **AutoLoc**.

---

## 4.3 Preparação dos notebooks de desenvolvimento

Os dois notebooks destinados ao ambiente cliente/demonstração receberam preparação completa com os softwares necessários para execução e testes do ambiente de desenvolvimento.

### Softwares instalados

| Software | Versão |
|---|---|
| Java | 25.0.1 |
| XAMPP | v3.3.0 |
| MySQL Workbench | 8.0.45 |
| Eclipse IDE | 4.37.0 |

Esses notebooks serão utilizados para:

- demonstração do sistema AutoLock;
- execução de ferramentas de desenvolvimento;
- testes de conectividade;
- validação da aplicação cliente.

Durante o processo, um dos notebooks apresentou falha de funcionamento e precisou ser substituído por outro equipamento funcional.

Após a substituição, a instalação foi concluída com sucesso em ambos os notebooks.

---

## 4.4 Recriação da mídia de instalação do Windows Server

A mídia de instalação preparada anteriormente apresentou falha durante o processo de utilização.

Devido a isso, foi necessária a recriação completa do pendrive bootável.

### Ferramenta utilizada

- Rufus

### Sistema operacional preparado

- Windows Server 2025

A nova mídia foi criada com sucesso, deixando o ambiente pronto para instalação futura.

---

## 4.5 Correção do servidor Linux Firewall

Durante os testes no servidor Linux Firewall, foi identificado um problema relacionado ao serviço **DNSMasq**, comprometendo a continuidade da configuração.

Como medida corretiva, optou-se por reiniciar completamente a configuração do ambiente.

Após a reconfiguração, o servidor foi configurado com sucesso como gateway principal da rede.

### Configurações implementadas

- configuração da interface LAN;
- definição da interface WAN;
- NAT;
- DNSMasq;
- firewall;
- regras de nftables;
- roteamento da rede;
- compartilhamento de internet.

### Configuração lógica aplicada

| Função | Configuração |
|---|---|
| Gateway da rede | 192.168.0.1 |
| DHCP | Ativo |
| NAT | Ativo |
| DNS | DNSMasq |
| Firewall | nftables |
| Roteamento | Ativo |

### Resultado obtido

- servidor funcionando como gateway;
- distribuição de rede funcionando;
- acesso à internet sendo transmitido corretamente;
- firewall operacional.

---

## 4.6 Reestruturação do servidor Linux de aplicação

Durante a validação do servidor Linux destinado à aplicação (**Tomcat + MySQL**), foi identificado que algumas ferramentas haviam sido instaladas em versões incorretas.

Como o ambiente precisava manter consistência técnica com os requisitos definidos para o projeto, foi tomada a decisão de reiniciar completamente a instalação.

### Motivo da reinstalação

- versões incorretas dos softwares;
- necessidade de padronização do ambiente;
- prevenção de incompatibilidades futuras.

### Planejamento

- reinstalação do Debian Linux;
- reinstalação correta do MySQL;
- reinstalação do Apache Tomcat;
- reconfiguração da rede.

Entretanto, esse processo não foi concluído neste dia.

---

## 4.7 Windows Server

Embora a mídia de instalação tenha sido preparada com sucesso, o Windows Server ainda não foi instalado neste segundo dia.

### Motivos

- prioridade operacional na configuração do Linux Firewall;
- indisponibilidade temporária de internet durante ajustes da infraestrutura.

---

## 4.8 Pendências ao final do dia

Ao término do segundo dia, permaneceram pendentes:

- instalação do Windows Server 2025;
- reinstalação do servidor Linux de aplicação;
- configuração do MySQL;
- configuração do Apache Tomcat;
- testes de integração entre servidores.

---

# 5. Conclusão do Dia 2

O segundo dia foi marcado principalmente pela estabilização da infraestrutura de rede e preparação dos ambientes cliente.

Apesar de contratempos técnicos, foram alcançados resultados importantes:

- notebooks preparados com ambiente de desenvolvimento;
- softwares instalados corretamente;
- mídia bootável do Windows Server recriada;
- Linux Firewall configurado com sucesso;
- gateway principal da rede definido;
- NAT funcional;
- firewall operacional;
- internet distribuída para a rede interna.

As atividades pendentes ficaram concentradas nos servidores de aplicação e Windows, programadas para continuidade nos próximos dias.