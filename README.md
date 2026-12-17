# Laboratório de Configuração de Rede Local (LAN)

## Objetivo
O projeto em questão tem como objetivo construir e implementar uma rede local (LAN) composta por cinco computadores interligados por meio de um switch. Para isso, serão realizadas as configurações de endereços IP de cada dispositivo e a execução de testes de conectividade para garantir a comunição entre os computadores.

### Cenário
Um pequeno escritório conta com cinco computadores que precisam estar conectados à mesma rede local (LAN), para que possam trocar informações e se comunicar de maneira eficiente.

### Tecnologias utilizadas
- Cisco Packet Tracer
- IPv4

## Topologia da Rede
Para conectar os computadores entre si, foi adotada a topologia em estrela, na qual cada dispositivo se conecta individualmente a um equipamento central, nesse cenario, o switch será usado.

### Equipamentos utilizados
- Cinco computadores (PCs)
- Switch Cisco 2960
- Cabos Ethernet

### Funcionamento
O switch identifica os dispositivos por meio do endereço MAC e registra em qual porta cada um está conectado. Dessa forma, encaminha o quadro (*frame*) apenas à porta do destinário. Em casos de destinos desconhecidos, o equipamento envia o quadro a todas as portas, exceto à porta de origem.

*Se houver interrupção no funcionamento do switch, toda a rede fica sem comunicação*

### Por que foi escolhida?
- Oferece melhor desempenho, pois cada computador tem uma conexão dedicada com o switch, reduzindo a colisão de quadros.
- A centralização das conexões facilita a correção de falhas.
- Problemas téncicos em um computador podem ser isolados e evitando interferencia entre os demais.
- Escabilidade permite adicionar novos dispositivos na estrutura se houver portas disponiveis. 

![Topologia em estrela com cinco computadores e um switch Cisco](screenshots/topology.png)
