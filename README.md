# ChargeGrid Intelligence

##EV Cahllenge 2026 - GoodWe +  FIAP

O ChargeGrid Intelligence é uma proprosta de solução inteligente para o gerenciamento sustentável de eletroposto, desenvolvida no contexto do EV Challenge 20026 em parceria entre GoodWe e FIAP.

O projeto busca integrar mobilidade elétrica, eficiência e monitoramento inteligente para otimizar o carregamento de veículos elétricos em ambientes comerciais e residenciais.

---

# Intrgrantes

- Akin Alexandre Mendes Martins - RM 572553
- Maria Eduarda Rocha Benjamim - RM 570554
- Pedro Henrique Neves - RM - 571382

---

# Problema

Com o crescimento acelerado da mobilidade elétrica pelo mundo, a demanda por infraestruturas de recarga mais eficientes e sustentáveis aumenta significamente.

Muitos eletropostos ainda operam sem gerenciamento inteligente de potência, controle automatizado de sessões e monitoramento energético eficiente, podendo gerar desperdícios de energia, sobrecarga elétrica e baixa eficiência operacional.

Além disso, a expansão dos veículos elétricos exige soluções capazes de integrar energia renovável, controle de consumo e comunicação inteligente entre equipamentos e usuários.

---

# Justificativa

A proposta surge da necessidade de tornar a mobilidade elétrica mais eficiente, sustentável e acessível.

O projeto utiliza como base o ecossistema GoodWe, integrando carregadores inteligentes da linha HCA/HCA G2, sistemas fotovoltaicos e monitoramento via plataforma SEMS.

---

# Proposta da Solução

O ChargeGrid Intelligence propõe uma plataforma inteligente para gerenciamento de eletropostos com foco em:

- Monitoramento em tempo real;
- Controle automático da potência de carregamento;
- Gerenciamento de sessões de recarga;
- Integração com energia solar;
- Eficiência energética;
- Comunicação inteligente entre sistema e usuário;
- Sustentabilidade operacional.

A solução integra os carregadores GoodWe HCA G2 com sistemas fotovoltaicos e monitoramento via aplicativo SEMS+, permitindo maior controle energético e redução de desperdícios.

---

# Sustentabilidade e Energias Renováveis

O projeto é fundamentado nos princípios de sustentabilidade e eficiência energética.

Os carregadores GoodWe HCA e HCA G2 permitem integração direta com sistemas fotovoltaicos, possibilitando o carregamento de veículos elétricos utilizando energia solar.

Além disso, o sistema oferece:

- controle inteligente de potência;
- carregamento com prioridade solar;
- integração com baterias;
- redução do desperdício energético;
- monitoramento remoto e otimização do consumo.

Essas características contribuem para:

- redução do impacto ambiental;
- incentivo ao uso de energias renováveis;
- maior eficiência energética;
- fortalecimento da mobilidade sustentável.

---

# Tecnologias Utilizadas

## Hardware e Infraestrutura
- GoodWe HCA / HCA G2
- Sistema fotovoltaico
- Plataforma SEMS+

## Comunicação e Integração
- Wi-Fi
- Bluetooth
- RS485
- LAN
- Modbus TCP

## Desenvolvimento
- Python
- GitHub
- Inteligência Artificial
- Monitoramento inteligente

---

# Funcionalidades Previstas

- Monitoramento remoto;
- Agendamento inteligente de carregamento;
- Controle dinâmico de carga;
- Controle energético automatizado;
- Dashboard de consumo;
- Integração com energia solar;
- Sistema de notificações e alertas.

---

# Viabilidade Técnica

A solução possui viabilidade técnica por utilizar tecnologias já presentes no ecossistema GoodWe.

Os carregadores da linha HCA G2 já oferecem:
- comunicação inteligente;
- controle dinâmico de carga;
- monitoramento via aplicativo;
- integração com sistemas fotovoltaicos;
- múltiplos modos de carregamento.

Isso reduz a necessidade de infraestrutura adicional complexa e facilita a implementação em:
- estacionamentos;
- condomínios;
- empresas;
- ambientes comerciais.

---

# Impactos Esperados

- Redução do desperdício energético;
- Otimização do carregamento de veículos elétricos;
- Maior eficiência operacional;
- Incentivo à mobilidade sustentável;
- Melhor gerenciamento energético;
- Expansão do uso de energias renováveis.

---

# Referências

- EV Volumes
- SAE J1772
- GoodWe HCA Series
- GoodWe HCA G2
- Plataforma SEMS+

## 🛠️ Sprint 2: Prova de Conceito Funcional (PoC)

Esta etapa apresenta a validação técnica da plataforma **ChargeGrid Intelligence**, simulando o subsistema de **Controle Automatizado de Sessões e Autenticação de Usuários** para os carregadores inteligentes GoodWe HCA G2.

### 🔌 Arquitetura do Sistema e Componentes

A PoC foi desenvolvida utilizando a plataforma de simulação Tinkercad, modelando a interface física de interação com o usuário no eletroposto.

* **Microcontrolador Arduino Uno:** Responsável pelo processamento local da lógica de controle, leitura dos periféricos e acionamento dos indicadores.
* **Teclado Matricial 4x4:** Interface de entrada de dados para digitação da senha/PIN de liberação do carregador GoodWe.
* **Display LCD 16x2 (via interface paralela/I2C):** Interface visual que orienta o usuário (ex: exibindo "Digite Senha", "Acesso Permitido", "Carregando...").
* **LED Verde:** Indicador visual de status de liberação da carga e operação ativa.
* **LED Vermelho:** Indicador visual de sistema bloqueado, espera ou erro de autenticação.
* **Resistores limitadores de corrente:** Proteção física dos LEDs para garantir a eficiência energética do circuito de sinalização.

### 📐 Diagrama de Conexões (Mapeamento de Pinos)

* **Teclado Matricial 4x4:** Conectado aos Pinos Digitais (D2 a D9) para varredura de linhas e colunas.
* **LEDs Indicadores:** LED Vermelho no Pino Digital D10 e LED Verde no Pino Digital D11.
* **Display LCD 16x2:** Conectado aos Pinos Analógicos (A0 a A5) configurados como saídas digitais para controle de dados (RS, E, D4, D5, D6, D7), otimizando o uso dos pinos do Arduino Uno.

---

### 💡 Justificativa Técnica, Sustentabilidade e Eficiência Energética

O subsistema de autenticação por teclado e display cumpre os requisitos ecológicos e operacionais da GoodWe por meio de três pilares:

1. **Combate ao Desperdício Energético (Vampire Draw):** Sem uma trava de segurança e liberação controlada, eletropostos comerciais e residenciais ficam vulneráveis ao uso não autorizado ou ao estado de *standby* prolongado consumindo carga da rede elétrica comercial. A PoC garante que o carregador só entre em regime de potência ativa após a validação do usuário.
2. **Controle de Demanda na Integração Fotovoltaica:** O PIN digitado pode estar atrelado ao perfil do usuário no ecossistema SEMS+. Isso permite que o sistema libere potências dinâmicas baseadas na disponibilidade de energia solar do momento (Modo Prioridade Solar), mitigando picos de carga na rede elétrica nos horários de ponta.
3. **Hardware de Baixo Consumo:** A escolha dos componentes simulados reflete um design focado em eficiência. Displays LCD sem retroiluminação constante e LEDs operando com correntes mínimas (através dos resistores) garantem que a própria infraestrutura de monitoramento consuma o mínimo de energia possível.

---

### 🚀 Instruções de Uso

1. **Estado Inicial:** O sistema exibe no LCD a mensagem `"Digite Senha"` e o **LED Vermelho** permanece aceso, indicando que o carregador GoodWe HCA G2 está bloqueado para segurança da rede.
2. **Inserção dos Dados:** O usuário deve digitar a credencial de acesso de 4 dígitos utilizando o teclado matricial.
3. **Validação:**
    * **Se a senha for correta:** O LCD exibirá `"Acesso Permitido"` seguido de `"Carregando..."`, o **LED Vermelho apaga** e o **LED Verde acende**, simulando o disparo dos relés de alta potência para o carregamento do veículo.
    * **Se a senha for incorreta:** O LCD exibirá `"Senha Incorreta"`, piscando o **LED Vermelho** e retornando ao estado inicial de bloqueio.