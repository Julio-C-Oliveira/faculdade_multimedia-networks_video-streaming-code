Contexto Geral
No 1º Trabalho, cada equipe projetou o conceito de uma aplicação multimídia, descrevendo sua finalidade, tipos de mídia, desafios de rede, limitações e escolhas arquiteturais. 
Agora, neste 2º Trabalho, vocês irão dar o próximo passo: implementar um protótipo funcional de transmissão de vídeo contínuo, explorando na prática dois protocolos fundamentais para aplicações multimídia em rede:
- RTSP (Real-Time Streaming Protocol) — controle da sessão (PLAY, PAUSE, etc.).
- RTP (Real-time Transport Protocol) — empacotamento e envio de frames de vídeo via UDP.
O objetivo é aproximar o conceito (Trabalho 1) da prática (Trabalho 2).

Descrição da Atividade
Cada equipe deverá implementar um cliente e um servidor de vídeo de fluxo contínuo, expandindo o código-base disponibilizado (RTSP + RTP).
O sistema final deve realizar:
No Cliente
Enviar comandos RTSP: SETUP, PLAY, PAUSE, TEARDOWN.
Receber pacotes RTP enviados por UDP.
Abrir esses pacotes, extrair os quadros JPEG.
Descompactar e exibir os quadros em tela.
No Servidor
Responder adequadamente aos comandos RTSP enviados pelo cliente.
Enquanto estiver no estado PLAY, recuperar periodicamente quadros JPEG.
Empacotar cada quadro em RTP e enviar via socket UDP para o cliente.
O código já possui muitas estruturas prontas, mas vocês deverão:
Revisar e completar o funcionamento do RTSP no cliente,
Revisar e completar o RTP no servidor,
garantir que o vídeo é transmitido corretamente,
integrar, dentro do possível, o protótipo desenvolvido à narrativa da aplicação multimídia criada no 1º Trabalho.
Em anexo, está a descrição detalhada da atividade e um código Python que executará parcialmente RTSP e RTP no cliente e no servidor. 

Entregáveis
As equipes devem entregar:
 Relatório técnico, em formato pdf, contendo Introdução; descrição do trabalho desenvolvido, com prints de tela demonstrando o correto funcionamento da aplicação; conclusões e lições aprendidas, até o dia 01/12/2025.
Código completo desenvolvido/utilizado;
Todas as equipes precisarão apresentar/explicar o código sendo executado e responder perguntas relacionadas a implementação. As apresentações ocorrerão em data a ser definida.
