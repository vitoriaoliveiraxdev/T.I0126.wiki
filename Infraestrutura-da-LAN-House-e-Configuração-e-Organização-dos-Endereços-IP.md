## 1. Organização da Infraestrutura

A infraestrutura da LAN House foi planejada para atender às necessidades do campeonato E-Game, contando com 13 computadores distribuídos entre diferentes funções.

A estrutura será composta por:

- **08 computadores de jogadores:** destinados à participação dos competidores nas partidas.
- **03 computadores de backup:** destinados a substituir equipamentos principais caso ocorra algum problema técnico.
- **01 computador do narrador:** destinado ao acompanhamento das partidas e à comunicação com os telespectadores. Está prevista a utilização de dois monitores para facilitar o acompanhamento das partidas e das ferramentas de comunicação.
- **01 computador servidor:** responsável pelo gerenciamento das estações por meio do software Timer Café.

## 2. Configuração e Organização dos Endereços IP

Para organizar a comunicação entre os equipamentos da LAN House, a equipe está utilizando como referência o endereço IP do roteador principal, definido como `192.168.0.100`.

A distribuição dos endereços IP segue uma sequência numérica, permitindo identificar cada equipamento conectado à rede.

O computador servidor do Timer Café utiliza o endereço IP fixo `192.168.0.101`, configurado como referência de conexão para os computadores clientes.

### 2.1 Distribuição dos Endereços IP

| Equipamento | Identificação | Endereço IP |
|---|---|---|
| Roteador | Principal | `192.168.0.100` |
| Servidor | SERVER | `192.168.0.101` |
| Jogador 01 | PC-JOGADOR-01 | `192.168.0.102` |
| Jogador 02 | PC-JOGADOR-02 | `192.168.0.103` |
| Jogador 03 | PC-JOGADOR-03 | `192.168.0.104` |
| Jogador 04 | PC-JOGADOR-04 | `192.168.0.105` |
| Jogador 05 | PC-JOGADOR-05 | `192.168.0.106` |
| Jogador 06 | PC-JOGADOR-06 | `192.168.0.107` |
| Jogador 07 | PC-JOGADOR-07 | `192.168.0.108` |
| Jogador 08 | PC-JOGADOR-08 | `192.168.0.109` |
| Backup 01 | PC-BACKUP-01 | `192.168.0.110` |
| Backup 02 | PC-BACKUP-02 | `192.168.0.111` |
| Backup 03 | PC-BACKUP-03 | `192.168.0.112` |
| Narrador | PC-NARRADOR | `192.168.0.113` |

*Observação: a tabela representa a distribuição planejada dos endereços IP. Os endereços dos computadores clientes deverão ser confirmados conforme a configuração efetivamente realizada.*

## 3. Objetivo da Organização da Rede

A organização dos endereços IP tem como objetivo facilitar a identificação dos equipamentos, manter a comunicação entre os dispositivos e permitir o gerenciamento das estações por meio do Timer Café.

Essa estrutura contribuirá para o funcionamento da infraestrutura tecnológica da LAN House, proporcionando maior organização dos computadores durante a realização do campeonato E-Game.

## 4. Próximas Etapas

- Finalizar a configuração dos endereços IP dos computadores clientes;
- Verificar a comunicação entre o servidor e as estações;
- Confirmar o reconhecimento dos computadores pelo Timer Café;
- Realizar testes de conexão e gerenciamento;
- Validar o funcionamento da infraestrutura de rede antes do campeonato.