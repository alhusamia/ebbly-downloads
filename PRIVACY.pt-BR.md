[English](PRIVACY.md) · **Português** · [Español](PRIVACY.es.md) · [Français](PRIVACY.fr.md) · [Deutsch](PRIVACY.de.md) · [العربية](PRIVACY.ar.md)

# Política de Privacidade — Ebbly

**Última atualização: 6 de outubro de 2026 · Vale para o Ebbly 1.0.0 em diante**

O Ebbly não coleta, não armazena e não transmite nenhum dado de uso. Não há análises de uso,
telemetria, relatório de falhas nem publicidade. O Ebbly não tem sistema de contas: você nunca
cria um perfil nem inicia sessão.

Este documento descreve exatamente o que o Ebbly lê, onde ele guarda e quando
ele usa a rede.

---

## O que fica no seu Mac

O Ebbly mede o seu disco, lê alguns ajustes do sistema e grava alguns arquivos pequenos na sua
própria máquina. Nada disso sai do seu Mac. A única exceção é a página Atualizações, que fica desativada até você ativá-la: veja
[Atualizações dos seus outros apps](#atualizações-dos-seus-outros-apps).

| Dado | Onde fica guardado |
|---|---|
| Seus ajustes: tema, escolhas da janela, quais módulos estão ativados, opções dos módulos, limpeza automática, escolhas de notificação, o último bloco que cada módulo mostrou, a etapa da primeira abertura | Preferências do macOS (`UserDefaults`) do Ebbly, `~/Library/Preferences/com.alhusamia.ebbly.app.plist` |
| Os ajustes do próprio Sparkle: se ele busca atualizações automaticamente e quando buscou pela última vez | O mesmo arquivo de preferências |
| Histórico de limpezas: quando, qual módulo, quanto liberou, como começou, um resumo de uma linha | `~/Library/Application Support/Ebbly/cleanup-history.json` |
| Espaço que o macOS manteve embora o Ebbly tenha pedido que o liberasse | `~/Library/Application Support/Ebbly/purge-holdouts.json` |
| Diário do Debloat: cada ajuste que o Ebbly alterou, o valor antes e depois, a versão (build) do macOS e quando | `~/Library/Application Support/Ebbly/debloat-journal.json` e, para as alterações feitas pelo auxiliar, `/Library/Application Support/Ebbly/debloat-journal.json` |
| Monitoramento do Debloat: quais recursos o macOS reativou e quando (os últimos 20 eventos) | `~/Library/Application Support/Ebbly/debloat-watch.json` |
| O perfil do Debloat, como ele fica preparado para a sua aprovação | `~/Library/Application Support/Ebbly/Profiles/Ebbly.mobileconfig` |
| O idioma e a voz da sua Siri, salvos enquanto o Apple Intelligence está desativado para que o Ebbly possa restaurá-los | `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` |
| Monitoramento do Apple Intelligence (só se você o ativar): o último estado que ele viu e um registro das mudanças | `~/Library/Application Support/Ebbly/ai-watch-state.json` e `~/Library/Logs/Ebbly/ai-watch.jsonl` |
| Um backup do banco de dados de assinaturas do macOS, só se você remover assinaturas restantes do Apple Intelligence de contas apagadas | `/Library/Application Support/Ebbly/backups/` |
| Downloads de atualizações | A pasta de cache do Sparkle, `~/Library/Caches/com.alhusamia.ebbly.app/` |
| Os últimos resultados da página Atualizações e os downloads de uma atualização enquanto ela é instalada (ambos apagados quando você desativa Atualizações) | `~/Library/Caches/com.alhusamia.ebbly.updates/` |
| O último resultado da Verificação de malware: os arquivos que corresponderam às regras da Apple e quantos arquivos ela verificou, e uma cópia temporária das regras da Apple enquanto uma verificação roda | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/` |
| Os achados da Proteção em tempo real, a contagem do dia de arquivos novos verificados e de quais achados ela já avisou | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/live.json` |
| O histórico da Atividade de rede, só se você ativar **Gravar atividade de rede**: dos últimos 7 dias, os apps que se conectaram, os endereços e portas a que se conectaram e os dados que enviaram e receberam (no máximo 20 MB; apagado quando você desativa a gravação ou o módulo) | `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` |
| A lista do Firewall: os endereços e intervalos que você escolheu bloquear, de quem é cada um, o app de onde você o bloqueou (se foi pela Atividade de rede), quando, e o número que o filtro de pacotes deu ao Ebbly ao ser ligado, com a hora em que o Mac iniciou pela última vez | `/Library/Application Support/com.alhusamia.ebbly/firewall.json` (legível só pelo root (a conta do sistema), gravada só pelo auxiliar) |
| As regras, perfis e ajustes do Firewall: para cada app ou programa, se ele é permitido ou bloqueado, com os endereços, portas e pastas que você escolheu | `/Library/Application Support/com.alhusamia.ebbly/rules.json` (legível apenas pelo root (a conta do sistema), gravado apenas pelo helper) |
| Os apps novos que esperam sua decisão (no máximo 200) e, por dia, quantas conexões uma regra teria bloqueado | `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json` (sua própria pasta Caches) |

Você pode apagar tudo isso quando quiser. O [README.pt-BR.md](README.pt-BR.md#desinstalação) lista os
comandos. Apagar esses arquivos faz o Ebbly esquecer o histórico e os ajustes. Se você apagar os
diários do Debloat enquanto houver recursos do Debloat desativados, o Ebbly não consegue mais
restaurar os valores originais que salvou e passa a usar os padrões do macOS. Clique em **Reativar
tudo** antes.

### O que o Ebbly lê

O Ebbly lê estas coisas no seu Mac, para fazer o seu trabalho. Ele não envia nenhuma delas para
lugar nenhum.

- **Nomes e tamanhos de arquivos e pastas**, no disco inteiro depois que você concede o Acesso
  Total ao Disco. Ele não lê o que há nos seus documentos, fotos, e-mails ou mensagens. Ele mede
  quanto espaço eles ocupam. A Verificação de malware, Reduzir o índice do Mail e a Privacidade, abaixo, são as exceções.
- **Datas dos arquivos nos caches dos apps** (`~/Library/Caches` e, com Acesso Total ao Disco, a
  pasta de caches do contêiner de cada app, `~/Library/Containers/<app>/Data/Library/Caches`):
  quando cada um foi criado, alterado ou lido pela primeira vez, e **quando cada app foi aberto pela
  última vez**, como o Spotlight registra, para saber quais caches nada usa. Ele não abre os
  arquivos.
- **A estimativa do próprio Homebrew**, se o Homebrew estiver instalado: o Ebbly roda
  `brew cleanup -n`, que não muda nada, com a atualização automática e as estatísticas do Homebrew
  desligadas, e só quando o Homebrew já tem a lista de pacotes, para que ele não acesse a internet.
- **As listas do próprio Docker**, se o Docker já estiver em execução neste Mac: os nomes, tamanhos,
  datas e etiquetas de projeto dos volumes, e se algum contêiner os usa. O Ebbly pergunta com a
  ferramenta `docker`, só por um socket deste Mac, nunca a um Docker em outro computador. Ele nunca
  inicia o Docker e não abre os volumes.
- **Alguns arquivos do sistema:** o arquivo de elegibilidade do Apple Intelligence, o banco de
  dados de assinaturas de recursos do macOS, a lista de perfis de configuração instalados e o banco
  de dados da Conta Apple (somente leitura, para saber se a sincronização da Siri com o iCloud está
  ativada).
- **Os nomes das contas de usuário deste Mac**, para dizer qual conta mantém o Apple Intelligence
  ativado.
- **O estado do macOS:** a versão e o build, se a Proteção de Integridade do Sistema está ativada,
  se o Mac está inscrito em gerenciamento de dispositivo, os nomes dos processos em execução (para
  conferir se um interruptor do Debloat fez efeito) e algumas linhas do registro do sistema que
  anotam as decisões de análise do próprio macOS (para conferir se o interruptor de análises
  funcionou).
- **Sua biblioteca de Fotos, só na página Fotos e só depois que você clicar em Permitir.** O Ebbly lê a
  data e o tamanho de cada item, se é um Favorito ou foi editado, e uma pequena prévia, e compara as prévias
  no seu Mac (com o Vision, da Apple) para achar fotos parecidas. As prévias e as impressões digitais feitas
  a partir delas ficam na pasta do Ebbly na sua Biblioteca, neste Mac. Nada é enviado a lugar nenhum e
  nada é baixado do iCloud.
- **Arquivos de imagem nas pastas que a página Fotos pesquisa, só se você permitir o Acesso Total ao Disco.** O
  Ebbly lê esses arquivos no seu Mac para achar cópias e fotos parecidas. As miniaturas e as impressões
  digitais feitas a partir deles ficam na pasta do Ebbly na sua Biblioteca, neste Mac. Nada é enviado a
  lugar nenhum.
- **As regras de malware da Apple e seus arquivos, só para a Verificação de malware.** Ela lê as regras que o XProtect da Apple guarda no seu Mac (`XProtect.yara` e `XPScripts.yr`, no pacote XProtect em `/private/var/protected` ou `/Library/Apple`) e, quando você clica em **Verificar** ou **Verificar tudo**, ou quando a Visão Geral verifica, o conteúdo dos arquivos dos lugares que ela confere: seus apps, Downloads, itens em segundo plano, `~/Library/Application Support` e, em **Verificar tudo**, sua pasta pessoal e `/Users/Shared`. Ela os lê e nunca os executa. A comparação acontece em um processo separado do Ebbly, neste Mac. Ela guarda o último resultado (de cada correspondência: o caminho, a família de malware e a regra, onde foi encontrada, o tamanho e a data; e quantos arquivos foram verificados, a versão das regras da Apple e quando a verificação rodou) na própria pasta, `~/Library/Caches/com.alhusamia.ebbly.malwarescan/`, com uma cópia temporária das regras enquanto uma verificação roda. Ela não usa a rede e não envia nada a lugar nenhum.
- **Arquivos novos, só para a Proteção em tempo real.** Ela vem desligada até você ligá-la. Com ela ligada e o Ebbly aberto (também na barra de menus), o macOS avisa o Ebbly quando um arquivo é criado ou alterado em `~/Downloads`, `~/Desktop`, `/Applications` e `~/Applications`. O Ebbly guarda os nomes só na memória, espera o arquivo parar de mudar, depois o lê e o compara com as regras da Apple, como a Verificação de malware. Ele lê os arquivos e nunca os executa, e não faz nada quando nada novo chega ou quando o Ebbly está fechado. Uma correspondência fica em `live.json`, na pasta da Verificação de malware (caminho, família, regra, tamanho e data), junto com a contagem do dia de arquivos verificados. Não usa rede e não envia nada a lugar nenhum.
- **O índice do Mail, só quando você executa Reduzir o índice do Mail na página Manutenção.** Ele reescreve o índice do Mail neste Mac (`Envelope Index`, em `~/Library/Mail`) para deixá-lo menor, não lê nada dele, não envia nada e guarda uma cópia ao lado até terminar.
- **Os backups de iPhone e iPad, os anexos baixados pelo Mail e as atualizações de aparelhos, só para Dados do Sistema.** Ele lista as pastas de backup em `~/Library/Application Support/MobileSync/Backup` e lê o nome do aparelho, o modelo e a data do último backup no `Info.plist` de cada backup, para mostrá-los na linha, e o identificador do aparelho, guardado só na memória para distinguir dois aparelhos, e nada mais. Lista os arquivos da pasta `Mail Downloads` do Mail e os arquivos `.ipsw` em `~/Library/iTunes`, só por nome e tamanho. Nada é aberto nem enviado; um backup, um anexo ou uma atualização só vai para o Lixo quando você aperta **Liberar**.
- **Qual fundo de tela você usa, só para Dados do Sistema.** Ele lê os ajustes de fundo de tela do macOS em `~/Library/Application Support/com.apple.wallpaper` e quais dos vídeos salvos ali estão abertos, para manter os que estão em uso. Lista os vídeos por nome, imagem, tamanho e data, e tira os nomes e as imagens de arquivos que o macOS já guarda nessa pasta. Nada é baixado nem enviado; os que você escolhe só vão para o Lixo quando você aperta **Liberar**.
- **O que as ferramentas de IA deixam, só para Dados do Sistema.** Ele mede as pastas exatas que ferramentas como Claude Code, OpenCode, Windsurf e Open Design mantêm, só por tamanho e data, e lê para onde apontam os links em `~/.local/bin`, para manter a versão em uso. Nunca abre uma conversa, um login, um ajuste ou um banco de dados. Nada é enviado.
- **O tamanho do seu Lixo, só depois de Liberar.** Quando a tela Pronto, depois de um Liberar, mostra o que ainda resta a fazer, e quando Requer atenção lista o que uma página moveu para o Lixo, o Ebbly lê o tamanho de `~/.Trash` (os registros da própria pasta, não o conteúdo dos seus arquivos) e o espaço livre do disco. Isso exige Acesso Total ao Disco; sem ele, o Lixo não aparece. Nada é guardado nem enviado, e o Ebbly só esvazia o Lixo quando você pressiona **Liberar** na linha dele e confirma.
- **O histórico e os cookies dos seus navegadores, os bancos de dados de permissões e os nomes das redes Wi-Fi salvas, só para a Privacidade.** Ela conta as páginas, os sites e os downloads nos bancos de dados de histórico e de cookies do Safari, Chrome, Edge, Brave, Arc, Vivaldi e Opera, e lê o tamanho do arquivo de cookies do Safari, só neste Mac, abrindo-os somente para leitura e sem guardar nada. Ela lê quais apps podem usar a câmera, o microfone, a gravação de tela, o Acesso Total ao Disco e permissões parecidas nos bancos de dados de permissões do macOS (`TCC.db`, na sua Biblioteca e em `/Library`), e os nomes das redes Wi-Fi que o Mac lembra, com `networksetup`. As duas listas são somente leitura: o Ebbly nunca altera uma permissão nem esquece uma rede. Nada é enviado para lugar nenhum. **Limpar** move os arquivos do próprio navegador para o Lixo só quando você aperta e confirma, e só com esse navegador fechado. Senhas, favoritos, extensões e ajustes nunca são tocados.
- **O que apps e navegadores adicionam ao seu Mac, só para Extensões.** Ela pergunta ao registro de extensões do macOS (`pluginkit -mAv`) quais extensões de apps estão instaladas e mantém só as de terceiros (não as da Apple, não as que ficam em `/System`, não as do próprio Ebbly). Ela lê as pastas de extensões do Chrome, Edge, Brave, Arc, Vivaldi e Opera (o nome de cada extensão em `manifest.json` e `_locales`, os nomes dos perfis em `Local State` e o tamanho das pastas) e as pastas de plug-ins em `~/Library` e `/Library` (QuickLook, Spotlight, PreferencePanes, Internet Plug-Ins, Screen Savers, Input Methods e plug-ins de áudio), com o nome de cada pacote e o nome de quem assinou o código. Os pacotes da própria Apple ficam ocultos. Tudo fica neste Mac e nada é enviado a lugar nenhum. O Ebbly muda duas coisas, e só quando você aperta um botão: o ajuste de ligar e desligar de uma extensão de app (`pluginkit -e use` ou `-e ignore`, o mesmo ajuste que Ajustes do Sistema > Geral > Itens de Início e Extensões usa) e move seus próprios plug-ins em `~/Library` para o Lixo. Ele nunca remove as extensões de um navegador (isso é feito no navegador), nunca altera plug-ins compartilhados em `/Library` (só os mostra no Finder) e nunca mexe em extensões do kernel ou do sistema.
- **Como o seu Mac está, só para Saúde.** Lê, apenas neste Mac: a carga de cada núcleo do processador (`host_processor_info`), os programas que usam o processador (`ps -Aeo pcpu=,comm=`, agrupados sob o app, a extensão ou o serviço a que pertencem e com o nome que esse app dá a si mesmo), o uso e a pressão da memória (`host_statistics64`, `kern.memorystatus_vm_pressure_level`), o swap (`vm.swapusage`), a carga, o número de ciclos e a temperatura da bateria (as fontes de energia do macOS e a entrada da bateria no registro do sistema), a condição e a capacidade máxima da bateria como o macOS as informa (`system_profiler SPPowerDataType`, no máximo uma vez a cada 10 minutos), o nível de calor informado pelo macOS (`ProcessInfo.thermalState`) e quando o Mac foi iniciado pela última vez (`kern.boottime`). Enquanto a página Saúde ou o painel da barra de menus está aberto, lê os apps mais ativos a cada 3 segundos e, uma vez por segundo para os gráficos ao vivo, o processador, a memória, a carga dos gráficos, a temperatura do chip e da bateria, quantos bytes a rede e os discos moveram (só os totais, nunca o que eram nem para onde foram) e a energia que o Mac consome. Mede o processador e os apps mais ativos uma vez por minuto enquanto a janela do Ebbly está aberta (a cada 10 minutos quando outro app está à frente) e uma vez quando o Ebbly abre. A verificação do Início faz uma leitura leve: pressão da memória, bateria, calor e quando o Mac foi iniciado, sem amostra do processador e sem `ps`. Enquanto o ícone aparece na barra de menus, também faz a leitura dos gráficos a cada 5 segundos com o painel fechado, para que já tenham uma linha quando você o abrir: sem `ps` e sem `system_profiler`, e não enquanto a tela está desligada. O último minuto dos gráficos fica só na memória. Para parar isso, desative **Saúde** em Ajustes > Módulos. Só lê mais em segundo plano se você ativar **Quando o seu Mac requerer atenção** em Ajustes > Notificações. Nesse caso, enquanto o Ebbly está aberto, também na barra de menus, lê a carga do processador, a pressão da memória, a carga da bateria, se o Mac está conectado à energia e o calor uma vez por minuto, e de novo quando o macOS informa uma mudança, sem `ps` e sem `system_profiler`. A outra exceção também é escolha sua: com **Processador** ou **Memória** ao lado do ícone na barra de menus (Ajustes > Geral), lê só esse número, a carga do processador a cada 3 segundos ou o uso da memória a cada 10 segundos, sem `ps` e sem `system_profiler`, e não enquanto as telas ou o Mac estão em repouso. **Espaço livre** ali lê o espaço livre do disco uma vez por minuto. Não altera nada e não envia nada a lugar nenhum. No disco, guarda apenas quando cada um desses avisos apareceu pela última vez, junto com os ajustes do Ebbly.
- **As conexões dos seus apps, só para a Atividade de rede.** A Atividade de rede executa o `nettop`, uma ferramenta que o macOS inclui e que lista as conexões abertas de cada app. O Ebbly lê o nome de cada app, o endereço e a porta a que ele está conectado, se usa TCP ou UDP e quantos dados enviou e recebeu, e descobre quem é o dono de cada endereço por uma lista embutida no app (do iptoasn.com, Public Domain Dedication and License v1.0, de 28 de outubro de 2026). O Ebbly nunca baixa essa lista e não consulta nenhum endereço online. **Agora** lê uma vez cada vez que a página é desenhada e não salva nada no disco. Se você ativar **Gravar atividade de rede** (desativado por padrão), o Ebbly guarda um histórico dos últimos 7 dias, no máximo 20 MB, em `~/Library/Caches/com.alhusamia.ebbly.networkactivity/`. Desativar a gravação, ou desativar o módulo, apaga o histórico. Só o app Ebbly grava, e só enquanto está aberto. A Atividade de rede não bloqueia conexões por conta própria (quem bloqueia é o Firewall, por um botão numa linha), não lê o que os apps enviam e não envia nada a lugar nenhum. Uma conexão com menos de cerca de dois segundos pode passar despercebida.
- **As portas abertas dos seus programas, só para a Atividade de rede.** Quando o Ebbly inicia, quando a página abre, ao atualizar e depois de um Encerrar, o Ebbly pergunta ao macOS quais programas da sua conta de usuário esperam por conexões: o nome e o lugar de cada um no disco, o número do processo e a hora de início, os números das portas e os endereços, e a pasta em que ele trabalha, cujo nome ajuda a distinguir duas cópias de um programa. No arquivo de cada programa, ele lê quem o assinou. Ele não lê nada do que enviam ou recebem, mantém a lista só na memória e não envia nada a lugar nenhum. Programas de outros usuários não são lidos.
- **Os endereços que você bloqueia, só para o Firewall.** Ele guarda a lista que você monta com **Adicionar endereço…** e com **Bloquear** nas linhas da Atividade de rede (veja a tabela acima) e pergunta ao filtro de pacotes do macOS, com o `pfctl`, o que ele está fazendo agora. Não lê tráfego nem nomes de sites. A lista fica neste Mac, legível só pelo root (a conta do sistema), e nada é enviado a lugar nenhum. Remover uma entrada, ou apagar o arquivo, a tira da lista. As regras de bloqueio ficam na memória do macOS e somem na próxima reinicialização.
- **Suas regras, só para o Firewall.** As regras dizem, para um app ou programa, se as conexões são permitidas ou bloqueadas, com um endereço, uma porta ou uma pasta se você quiser, e ficam reunidas em perfis. Ficam neste Mac, no arquivo da tabela acima, que só o helper grava. A Atividade de rede, que já vê as conexões, compara-as com as regras e guarda na sua pasta Caches os apps novos que nenhuma regra decidiu e a contagem diária de conexões que uma regra teria bloqueado; um app sai dessa lista quando você o decide. **Exportar…** grava `Ebbly rules <data>.json` na pasta Downloads, e **Importar…** lê um arquivo assim. Nada sai do seu Mac. Enquanto **Bloquear apps** está desativado, ou numa versão sem esse botão, uma regra de bloqueio não bloqueia nada: a Atividade de rede a mostra como **Bloquearia**. Enquanto está ativado, a cada nova conexão o macOS informa à extensão de rede do Ebbly qual app a abre e para qual endereço e porta, para que ela possa recusar o que suas regras bloqueiam. A extensão não olha o que uma conexão transporta e anota apenas quando começou e parou e quantas conexões viu e bloqueou, no registro deste Mac.

---

## Quando o Ebbly usa a rede

O Ebbly usa a rede para dois fins: **atualizações do próprio Ebbly** e, só se você ativar,
**procurar versões mais recentes dos seus outros apps**. Ele não tem análises de uso, início de sessão nem outra conexão.

### Quando ele busca atualizações

O Ebbly usa o [Sparkle](https://sparkle-project.org) para encontrar e instalar atualizações. Ele
acessa a rede nestes casos:

- quando você escolhe **Buscar Atualizações…** no menu Ebbly ou **Verificar Agora** nos Ajustes;
- cerca de uma vez por dia enquanto o Ebbly está aberto, se a busca automática estiver ativada.

A busca automática fica desativada até você ativar **Buscar atualizações automaticamente** nos
Ajustes ou responder sim à pergunta que o Sparkle faz uma vez, a partir da segunda abertura. Até
lá, o Ebbly não busca nada sozinho. Uma versão que você compila a partir do código-fonte não tem
chave de atualização e nunca busca nada.

Uma busca pede um arquivo ao GitHub:

```
https://github.com/alhusamia/ebbly-downloads/releases/latest/download/appcast.xml
```

Como em qualquer requisição web, o GitHub pode ver o seu endereço IP. A requisição também leva o
nome e a versão do Ebbly e a versão do Sparkle, no cabeçalho `User-Agent` habitual. O Ebbly
não envia perfil de sistema, informação de hardware nem identificador de espécie alguma. O perfil
de sistema opcional do Sparkle não está ativado. O tratamento que o GitHub dá a essa requisição
está na
[Declaração de Privacidade do GitHub](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement).

Se você aceitar uma atualização, o Sparkle a baixa do GitHub Releases. Toda atualização é assinada.
O Sparkle confere a assinatura com a chave pública que está dentro do Ebbly antes de instalar
qualquer coisa.

### Atualizações dos seus outros apps

A página **Atualizações** procura versões mais recentes dos apps do seu Mac. Ela fica **desativada por padrão**. Enquanto **Buscar
atualizações** estiver desativado, o Ebbly não contata nenhum dos endereços abaixo e não envia nada. Desativar também apaga os
resultados e os downloads guardados.

Quando está ativada, uma verificação pergunta a cada app apenas à fonte que ele usa:

- **Apps que se atualizam com o Sparkle:** o endereço do feed do próprio app e, só se você clicar em **Instalar**, o endereço de
  download do próprio app.
- **Apps da App Store:** `https://itunes.apple.com/lookup`. A requisição leva apenas o identificador do app (bundle identifier) e a região do seu Mac (o código do país).
- **Apps feitos com Electron:** o endereço de atualização do próprio app, lido do app (muitas vezes uma página em `github.com`).
- **Homebrew:** o Ebbly executa o `brew` no seu Mac, com a atualização automática e as análises do Homebrew desativadas. O
  `brew` lê o índice do Homebrew pela própria conexão; o Ebbly não envia nada por conta própria.

Uma verificação acontece quando você clica em **Atualizar** ou em **Ativar**, e quando a Visão Geral faz uma varredura e a
última verificação tem mais de dez minutos. Toda requisição usa só HTTPS (ela segue redirecionamentos para outros servidores HTTPS, por exemplo os servidores de arquivos do GitHub e redes de distribuição de conteúdo; um redirecionamento para outra coisa é recusado), não leva
cookies, desiste após 15 segundos sem resposta, e no máximo quatro correm ao mesmo tempo. O cabeçalho `User-Agent` diz `Ebbly/` e a versão. Como em
qualquer requisição da web, cada um desses servidores pode ver o seu endereço IP. O Ebbly não envia a lista dos seus apps, nenhum
perfil do sistema nem identificador de qualquer tipo: cada servidor é consultado apenas sobre o próprio app.

O Ebbly só instala uma atualização cuja assinatura do desenvolvedor confere, e guarda a versão antiga no Lixo.

### O que não é o Ebbly

Se você ativar o Apple Intelligence de novo, o macOS (não o Ebbly) pode baixar os modelos dele.
Quando você abre um app baixado, o macOS pode conferi-lo com a Apple. Essas são conexões do próprio
macOS.

---

## O que o Ebbly nunca faz

- Nunca envia a sua lista de arquivos, os números do seu disco, os seus ajustes, o histórico de
  limpezas nem os nomes das contas para lugar nenhum.
- Nunca lê o conteúdo dos seus documentos, fotos, e-mails ou mensagens. A página Fotos é uma exceção, e só se você permitir: veja acima. A Verificação de malware é outra: ela lê os arquivos dos lugares que confere, para compará-los com as regras da Apple, e não guarda nada do conteúdo deles. Reduzir o índice do Mail é a terceira: reescreve o índice do Mail neste Mac para deixá-lo menor, não lê nada dele, não envia nada e guarda uma cópia até terminar. A Privacidade é a quarta: ela conta o que seus navegadores guardam, como descrito acima, e não envia nada.
- Nunca pede que você crie uma conta nem que inicie sessão.
- Nunca relata falhas nem uso, nem ao desenvolvedor nem a ninguém.

### Sobre as permissões e o auxiliar

O Ebbly pede algumas aprovações, cada uma na janela do próprio macOS ou nos Ajustes do Sistema,
então ele nunca vê a sua senha:

- **Acesso Total ao Disco**, para medir tudo no disco e ler o estado do Apple Intelligence.
- **Um auxiliar privilegiado**, um daemon de inicialização (`com.alhusamia.ebbly.helper`) que faz as
  poucas tarefas que exigem um administrador. Ele só aceita clientes assinados pela mesma equipe de
  desenvolvimento do Ebbly e só executa operações que estão embutidas nele.
- **Um perfil de configuração**, somente se você desativar uma política do Debloat.
- **Fotos**, só se você clicar em Permitir na página Fotos, para achar fotos parecidas e vídeos grandes e mover os que você escolher para Apagados.
- **Notificações**, para avisar você quando algo terminou ou precisa de você.

O que o auxiliar e o perfil podem fazer está listado em [SECURITY.pt-BR.md](SECURITY.pt-BR.md).

---

## Crianças

O Ebbly é um utilitário para macOS e não se destina a crianças. Ele não coleta informação
pessoal de ninguém, de nenhuma idade.

## Mudanças nesta política

Se o comportamento do Ebbly mudar, este documento muda junto, e a data no topo muda também. O
histórico deste arquivo é público neste repositório: dá para ver exatamente o que mudou e quando.

## Contato

Dúvidas sobre privacidade, ou sobre qualquer ponto deste documento:

[GitHub Issues](https://github.com/alhusamia/ebbly-downloads/issues)
