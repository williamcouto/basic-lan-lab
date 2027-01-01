# Laboratório de Configuração de Rede Local (LAN)
![](https://img.shields.io/badge/Status-In_Progress-yellow)

## Objetivo
Implementar uma rede local (LAN) composta por cinco computadores conectados por um switch, configurando endereços IP e executando testes de conectividade para garantir a comunicação entre os dispositivos.

## Cenário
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

![Topologia em estrela com cinco computadores e um switch Cisco](screenshots/topology.png)

### Funcionamento
O switch identifica os dispositivos por meio do endereço MAC e registra em qual porta cada um está conectado. Dessa forma, encaminha o quadro (*frame*) apenas à porta do destinataário. Em casos de destinos desconhecidos, o equipamento envia o quadro a todas as portas, exceto à porta de origem.

### Vantagens da topologia em estrela
- **Desempenho**: cada computador na rede tem um enlace dedicado com o switch, o que reduz a disputa pelo meio de transmissão e suporta a comunicação simultânea. Isso acontece porque o tráfego é direcionado apenas para a porta de destino apropriada.
- **Centralização**: o switch concentra todas as conexões, permitindo administrar e monitorar a rede em um único ponto.
- **Resolução de problemas facilitada**: com a conexão individual dos dispositivos, é simples identificar onde está uma falha. Um computador ou cabo defeituoso pode ser isolado e corrigido sem afetar os demais, reduzindo a inatividade dos serviços.
- **Escalabilidade**: novos dispositivos podem ser adicionados sem alterar a estrutura, bastando haver portas disponíveis.

### Desvantagens da topologia em estrela
- **Custo elevado**: a topologia exige mais cabeamento, pois cada um dos dispositivos da rede precisa de uma ligação individual com o switch.
- **Ponto único de falha**: como todos os dispositivos dependem do switch central, se houver uma interrupção, a rede perderá a comunicação.
- **Complexidade em redes maiores**: conforme a rede cresce, o gerenciamento de cabos e conexões se torna trabalhoso, aumentando a necessidade de manutenção.
- **Gargalos**: como o tráfego da rede passa pelo switch, caso a largura da banda do switch for insuficiente para o volume de dados da rede, pode ocorrer uma queda de desempenho em picos.
---
## Endereçamento IPv4
A rede utilizada foi **192.168.1.0/24**, uma faixa de endereços privados que oferece 256 endereços IP, dos quais 254 podem ser atribuidos à dispositivos.
O primeiro endereço **192.168.1.0** identifica a rede e o último, **192.168.1.255** é o broadcast.

### Máscara de sub-rede
A notação /24 é equivalente à máscara de sub-rede **255.255.255.0** que destina 24 bits que identificam a rede e os 8 bits restantes para  identificar os dispositivos.
A máscara é simples de configurar porque os três octectos (grupo separado por ponto) são iguais em todos os dispositivos. Além disso, os 254 endereços permitem adicionar novos dispositivos na rede sem precisar trocar a faixa de endereços IP e reconfigurar os computadores.

### Tabela de endereçamento IPv4
Os endereços da rede foram configurados manualmente, ou seja, são estaticos. Não há gateway, pois a rede é local e não tem roteador.
| Dispositivo | Porta do switch | Endereço IPv4 | Máscara de sub-rede |
|:------------|----------|---------------|---------------------|
| PC0  | FastEthernet0/1	| 192.168.1.10 | 255.255.255.0   |
| PC1  |  FastEthernet0/2  | 192.168.1.11 | 255.255.255.0   |
| PC2  | FastEthernet0/3   | 192.168.1.12 | 255.255.255.0   |
| PC3  | FastEthernet0/4   | 192.168.1.13 | 255.255.255.0   | 
| PC4  | FastEthernet0/5   | 192.168.1.14 | 255.255.255.0   |
---
