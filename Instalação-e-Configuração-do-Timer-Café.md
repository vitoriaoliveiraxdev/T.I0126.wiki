## 1. Introdução

Para realizar o gerenciamento dos computadores da LAN House durante o campeonato E-Game, foi utilizado o software Timer Café, responsável pelo controle e gerenciamento das estações de trabalho.

A instalação foi realizada em uma máquina principal, configurada como servidor, e nos demais computadores, configurados como estações clientes.

## 2. Configuração do Servidor

O computador principal recebeu a instalação do Timer Café com o perfil **Completo (Principal)**, sendo configurado como servidor do sistema.

Durante a configuração, foram realizados os seguintes procedimentos:

- Definição de senha para proteção administrativa;
- Criação do serviço dedicado JOGOS para liberação das sessões do campeonato;
- Ativação da inicialização automática junto ao Windows;
- Configuração do modo de pausa, permitindo exibir a tela de bloqueio e travar teclado e mouse;
- Desativação da contabilização de acessos dos programas, buscando evitar sobrecarga na rede local durante as partidas.

## 3. Configuração das Estações Clientes

Nos demais computadores, foi instalado o módulo Timer Café Cliente, responsável pela comunicação com o servidor.

As configurações realizadas foram:

- Definição do endereço IP fixo do servidor (192.168.0.101);
- Configuração da inicialização automática junto ao Windows;
- Substituição da área de trabalho padrão pela interface do gerenciador;
- Proteção administrativa por senha;
- Restrição de acesso às ferramentas administrativas e aos recursos do sistema operacional.

Também foram aplicadas medidas de segurança para restringir o acesso à área de trabalho, barra de tarefas, Menu Iniciar, unidades de disco C:\ e D:\, combinação CTRL+ALT+DEL e Painel de Controle.

## 4. Etapa Atual do Projeto

A instalação e as configurações iniciais do servidor e das estações clientes já foram realizadas.

Atualmente, a equipe está trabalhando na finalização da comunicação e liberação dos computadores clientes por meio do endereço IP configurado para o servidor.

## 5. Próximas Atividades

- Finalizar a comunicação entre servidor e estações clientes;
- Verificar o reconhecimento dos computadores pelo servidor;
- Realizar testes de liberação e bloqueio das estações;
- Verificar o funcionamento das sessões do serviço JOGOS;
- Validar o funcionamento geral do sistema para utilização durante o campeonato E-Game.

## 6. Considerações Finais

A instalação e configuração do Timer Café representam uma etapa importante na preparação da infraestrutura da LAN House, permitindo centralizar o gerenciamento dos computadores e organizar sua utilização durante o campeonato.