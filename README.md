# WebAgent Hub

**Várias versões do Web Agent da TOTVS na mesma máquina, uma por cliente, sem desinstalar e reinstalar.**

Quem atende vários clientes Protheus sabe: cada WebApp exige a versão do Web Agent compatível com o seu servidor, e o instalador da TOTVS só aceita uma versão por vez. Trocar de cliente vira desinstalar, instalar outra versão e torcer para o atualizador automático não sobrescrever tudo.

O WebAgent Hub guarda cada versão numa pasta própria, cada uma na sua porta, e liga a versão certa quando o WebApp chama o agente.

## Veja funcionando

[![Passo a passo do WebAgent Hub (3 min)](docs/capa-video.png)](docs/WebAgentHub-Passo-a-Passo.mp4?raw=true)

Vídeo narrado de 3 minutos: baixar o Web Agent no WebApp, cadastrar o cliente no Hub, configurar a porta no WebApp, Acessar com login automático, roteador, porta compartilhada, tornar padrão e atualizador da TOTVS. Clique na imagem para baixar e assistir ([legenda .srt](docs/WebAgentHub-Passo-a-Passo.srt)).

## Download

Baixe a versão mais recente em **[Releases](../../releases/latest)**:

| Sistema | Arquivo |
|---|---|
| Windows (instalador) | `WebAgentHub-x.y.z-Setup-Windows.exe` |
| Windows (portátil, sem instalar) | `WebAgentHub-x.y.z-Portable-Windows.exe` |
| macOS com chip Apple (M1, M2, M3…) | `WebAgentHub-x.y.z-mac-chip-M.dmg` |
| macOS com processador Intel | `WebAgentHub-x.y.z-mac-Intel.dmg` |
| Linux (qualquer distribuição) | `WebAgentHub-x.y.z-linux.AppImage` |
| Linux (Debian, Ubuntu e derivados) | `WebAgentHub-x.y.z-linux-deb.deb` |

## O que ele faz

- **Nova versão**: escolha o instalador do Web Agent baixado no WebApp do cliente (engrenagem › Agente Local). O Hub instala em modo silencioso, guarda a versão numa pasta própria e sugere uma porta livre.
- **Uma porta por cliente**: vários Web Agents rodando ao mesmo tempo. No WebApp do cliente, em Agente Local, marque *Habilita* e informe a porta do ambiente.
- **Acessar**: abre o WebApp do cliente. No Windows, com o *Preenchimento automático* ligado, digita usuário e senha na tela de login (a senha fica cifrada no cofre do sistema).
- **Roteador**: se o agente estiver desligado, quando o WebApp chama, o Hub liga sozinho a versão cadastrada naquela porta.
- **Porta compartilhada**: para WebApps com porta fixa, vários clientes podem usar a mesma porta. Só um fica ativo por vez.
- **Tornar padrão**: define a versão que atende a porta padrão 21021.
- **Atualizador da TOTVS**: quando um WebApp pede uma versão nova, o Hub aplica a atualização só no ambiente daquele cliente, sem bagunçar os outros.
- **Histórico e Diagnóstico**: tudo fica registrado, e uma tela mostra o que o sistema enxerga (protocolo, processos, portas).

O manual completo está dentro do app: botão **Manual** ou tecla **F1**.

## Instalação

O app ainda não tem assinatura digital, então o sistema pede uma confirmação na primeira vez:

- **Windows**: se aparecer "O Windows protegeu o computador", clique em **Mais informações › Executar assim mesmo**.
- **macOS**: abra o `.dmg`, arraste o WebAgent Hub para Aplicativos e, na primeira vez, clique com o **botão direito › Abrir**. Se o macOS disser que o app está danificado, rode no Terminal: `xattr -cr "/Applications/WebAgent Hub.app"`.
- **Linux (AppImage)**: dê permissão de execução (`chmod +x WebAgentHub-*.AppImage`) e abra.
- **Linux (.deb)**: `sudo apt install ./WebAgentHub-*-linux-deb.deb`.

## Observações

- Este repositório traz apenas os instaladores. O código-fonte não é público.
- O WebAgent Hub é uma ferramenta independente e não é um produto da TOTVS. O Web Agent continua sendo baixado do WebApp de cada cliente.
- Testado no Windows e no macOS. O Linux ainda não foi testado numa máquina real.

---

Desenvolvido por **Geanlucas Sousa** · 2026. Todos os direitos reservados. Veja [LICENSE](LICENSE).
