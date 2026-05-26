```markdown
# DIA 1 - Data: 15/05/2026

# 1. Atividades realizadas

## 1.1 Objetivo do dia

O objetivo do primeiro dia foi iniciar a separação, identificação e preparação dos equipamentos físicos (hardware) que seriam utilizados na infraestrutura do projeto **AutoLoc**.

Como se trata de um ambiente montado com equipamentos disponíveis em laboratório, parte significativa do tempo foi destinada à seleção de máquinas funcionais e preparação inicial dos dispositivos.

---

## 1.2 Seleção dos equipamentos

Durante o início do projeto, houve dificuldade para localizar equipamentos em condições adequadas de funcionamento.

### Notebooks

Inicialmente foram selecionados dois notebooks para utilização no projeto.

Entretanto:

- os primeiros equipamentos testados apresentaram falhas;
- outros notebooks precisaram ser testados;
- diversos equipamentos apresentavam lentidão excessiva ou não inicializavam corretamente.

Após múltiplas tentativas, foram finalmente encontrados dois notebooks funcionais, ambos com Windows 10 já instalado.

Mesmo funcionando, os equipamentos apresentavam desempenho limitado, porém suficiente para a finalidade do projeto.

Como os notebooks foram encontrados apenas no final do período, não houve tempo hábil para configurações adicionais.

---

### Servidor Linux Firewall

O equipamento destinado ao servidor Linux responsável pelo firewall também apresentou dificuldades na seleção.

#### Problemas encontrados

- máquinas sem funcionamento adequado;
- falhas de inicialização;
- equipamentos indisponíveis ou inadequados para uso.

Após diversos testes, foi encontrado um computador compatível com a necessidade do projeto.

Porém, como a seleção ocorreu apenas no final do dia, não houve tempo para instalação do sistema operacional Debian Linux.

---

### Servidor Windows Server

O equipamento destinado ao servidor Windows foi encontrado em funcionamento adequado.

Entretanto, a instalação do sistema operacional não pôde ser iniciada imediatamente devido à ausência de mídia bootável.

O processo dependia da disponibilidade de um notebook funcional para criação do pendrive de instalação.

Após a disponibilidade dos notebooks, foi criado:

- pendrive bootável utilizando Ventoy;
- imagem ISO do Windows Server 2025.

Com isso, o ambiente ficou preparado para instalação no próximo dia.

---

### Servidor Linux MySQL / Tomcat

O computador destinado ao servidor de aplicação e banco de dados apresentou funcionamento adequado.

Nesse equipamento foi realizada:

- instalação inicial do Debian Linux.

Devido ao tempo reduzido, nenhuma configuração adicional foi executada neste primeiro dia.

Serviços como:

- MySQL;
- Tomcat;
- rede;
- segurança;
- conectividade.

ficaram programados para etapas posteriores.

---

### Roteador / Access Point

O roteador selecionado para o projeto foi testado com sucesso.

O equipamento apresentou funcionamento normal e sua configuração inicial já foi realizada.

Esse dispositivo será utilizado posteriormente como Access Point da infraestrutura interna.

#### Equipamento

- Roteador D-Link Dual Band

---

## 1.3 Identificação física dos equipamentos

Para facilitar a organização e evitar erros durante a montagem da infraestrutura, todos os equipamentos receberam identificação física.

Foram aplicadas etiquetas/fita identificadora em:

- computadores;
- notebooks;
- roteador;
- cabos de rede.

Esse procedimento facilita:

- rastreabilidade dos dispositivos;
- organização física;
- identificação rápida durante troubleshooting;
- redução de erros de conexão.

---

# 2. Inventário inicial da infraestrutura

Com base na seleção realizada no primeiro dia, a infraestrutura definida inicialmente foi:

---

## 2.1 Equipamentos

| Equipamento | Quantidade | Finalidade |
|---|---|---|
| PC Debian Linux Firewall | 1 | Firewall / Gateway |
| PC Debian Linux Aplicação | 1 | MySQL + Tomcat |
| PC Windows Server 2025 | 1 | Serviços Windows |
| Notebook Windows 10 | 2 | Demonstração / cliente |
| Monitores | 2 | Exibição do software AutoLock |
| Roteador D-Link Dual Band | 1 | Access Point |
| Cabos de rede | 6 | Conectividade física |

---

## 2.2 Estrutura lógica planejada

### Linux Firewall

- 2 interfaces de rede;
- conexão WAN;
- gateway da rede.

### Servidor Linux Debian

- 1 interface de rede;
- hospedagem Tomcat;
- hospedagem MySQL.

### Windows Server 2025

- serviços Windows corporativos.

### Roteador D-Link

- funcionamento como Access Point.

### Notebooks

- demonstração do AutoLock.

---

# 3. Conclusão do Dia 1

O primeiro dia foi dedicado majoritariamente à preparação da infraestrutura física.

Apesar das dificuldades com equipamentos indisponíveis ou defeituosos, foi possível:

- selecionar notebooks funcionais;
- preparar pendrive bootável com Windows Server 2025;
- selecionar servidor Linux Firewall;
- instalar Debian no servidor Linux de aplicação;
- configurar roteador inicial;
- etiquetar os equipamentos;
- definir inventário inicial da infraestrutura.

Embora poucas configurações técnicas tenham sido executadas, esta etapa foi essencial para garantir a continuidade do projeto nos próximos dias.
```
