# Pombo Infiltrado

Jogo 3D de navegador em que todo mundo é agente secreto disfarçado de pombo. Descubra quem é jogador no meio dos NPCs antes que descubram você.

## Como rodar

O jogo inteiro está em `index.html`, sem instalação. Abra em um navegador com WebGL2.

## Modos

- **Clássico:** todos contra todos, com armas. Ganha o último vivo.
- **Times:** vermelho contra azul, com fogo amigo.
- **Um assassino:** um assassino contra os pombos reais.
- **Infecção:** quem cai volta como assassino (3 jogadores ou mais).

Mapas: Telhado e Praça.

## Controles

| Ação | PC | Celular |
|---|---|---|
| Andar | WASD | arrastar do lado esquerdo |
| Olhar | mouse | arrastar do lado direito |
| Correr / voar | Shift / Espaço | botões |
| Ciscar / escorar | E / C | botões |
| Atirar / mirar | clique ou F / botão direito | botões |
| Trocar de arma | 1 a 8 ou roda do mouse | tocar na arma |

## Jogar online

1. Uma pessoa toca em **Criar sala** e manda o link da sala.
2. As outras abrem o link, põem o nome e tocam em **Entrar**. Não precisa de conta.

Os aparelhos se conectam direto entre si (WebRTC, com a biblioteca [PeerJS](https://peerjs.com)). O servidor público gratuito da PeerJS só apresenta um ao outro. A partida roda no aparelho de quem criou a sala: se essa pessoa fechar a página, o jogo acaba para todos.

Se não conectar, tentem no mesmo Wi-Fi. Algumas redes, principalmente 4G, bloqueiam conexão direta.

## Arquivos

- `index.html`: o jogo inteiro
- `peerjs.min.js`: PeerJS 1.3.2, licença MIT (`peerjs.LICENSE.txt`)
