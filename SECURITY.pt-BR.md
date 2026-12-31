[English](SECURITY.md) · **Português** · [Español](SECURITY.es.md) · [Français](SECURITY.fr.md) · [Deutsch](SECURITY.de.md) · [العربية](SECURITY.ar.md)

# Política de Segurança

O Ebbly é um app gratuito para macOS. Ele roda com a sua conta de
usuário normal. Para as poucas tarefas que exigem um administrador, usa um auxiliar privilegiado
que você aprova uma vez. Ele não coleta nenhum dado sobre você. Este documento explica exatamente o
que o Ebbly toca no seu Mac e como relatar um problema.

## Como relatar uma vulnerabilidade

Use o relato privado de vulnerabilidades do GitHub:
[relatar uma vulnerabilidade](https://github.com/alhusamia/ebbly-downloads/security/advisories/new).
Inclua os detalhes e os passos para reproduzir. Por favor,
não abra uma issue pública para um relato de segurança. Você recebe uma confirmação em poucos dias.

O que conta: qualquer coisa que permita a outro programa fazer o auxiliar executar o que você não
pediu, que permita ao Ebbly apagar ou alterar algo que não deveria, ou que permita instalar uma
atualização sem a assinatura da versão.

## Versões com suporte

As correções de segurança entram só na versão mais recente. Atualize sempre para a versão mais nova
em [Releases](https://github.com/alhusamia/ebbly-downloads/releases/latest), com **Buscar
Atualizações…**.

## O que o Ebbly faz no seu Mac

### Rede

O Ebbly faz conexões de rede para atualizações. Quando você escolhe **Buscar
Atualizações…** (ou **Verificar Agora** nos Ajustes) e, se você ativou **Buscar atualizações
automaticamente**, cerca de uma vez por dia enquanto ele está aberto, ele lê o feed de atualizações
hospedado junto com as versões no GitHub (`appcast.xml`). Se você aceitar uma atualização, ele
baixa a nova versão do GitHub Releases. Nada é enviado sobre você, e o perfil de sistema opcional
do Sparkle não está ativado.

O módulo Atualizações vem desativado e não contata nada enquanto estiver assim. Depois de ativado, contata o endereço de atualização de cada app instalado (um feed do Sparkle ou um arquivo de atualização do Electron), `itunes.apple.com` para apps da App Store (só o identificador do app e a região do seu Mac) e, pelo `brew`, o Homebrew. Só HTTPS, sem cookies, sem a lista dos seus apps. Só instala uma atualização do Sparkle cuja assinatura do desenvolvedor, assinatura de código e requisito de assinatura conferem, como a [Política de Privacidade](PRIVACY.pt-BR.md) descreve.

Não há análises de uso, telemetria nem relatório de falhas. Os detalhes estão na
[Política de Privacidade](PRIVACY.pt-BR.md).

### Onde ficam os seus dados

Tudo fica no seu Mac. Os arquivos do Ebbly estão em `~/Library/Application Support/Ebbly/`,
`~/Library/Logs/Ebbly/`, no arquivo de preferências `~/Library/Preferences/com.alhusamia.ebbly.app.plist`
e, para o que o auxiliar grava, em `/Library/Application Support/Ebbly/`. A
[Política de Privacidade](PRIVACY.pt-BR.md) lista cada arquivo. Nada disso é enviado para lugar
nenhum.

### O que o Ebbly apaga

| O quê | Onde | Feito por |
|---|---|---|
| Caches de apps que estão fechados | A pasta de cache do sistema de cada usuário (`/var/folders/…/C`), exceto os caches da própria Apple. As pastas `Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `DawnGraphiteCache`, `DawnWebGPUCache`, `GrShaderCache`, `ShaderCache` e `CachedData` dentro de um perfil Chromium ou Electron em `~/Library/Application Support`. | O app, como você |
| Relatórios de diagnóstico e de falhas com mais de 7 dias | `/Library/Logs/DiagnosticReports` e `~/Library/Logs/DiagnosticReports`. Um arquivo que você não pode apagar é ignorado. | O app, como você |
| Recursos do sistema sem uso, modelos do Apple Intelligence liberados, arquivos que os apps marcaram como removíveis | O próprio serviço de limpeza do macOS (CacheDelete). O Ebbly o aciona em um processo filho de vida curta, para que uma falha ali não derrube o app. | O macOS |
| Cópias locais de arquivos da nuvem | Uma pasta da nuvem por vez (`~/Library/CloudStorage/…` ou iCloud Drive). Somente arquivos que já foram enviados e não têm conflito. Os arquivos continuam na nuvem. | O app, como você |
| Histórico de versões de documentos | `/System/Volumes/Data/.DocumentRevisions-V100` | O auxiliar |
| Versões anteriores dos documentos que você escolhe | Pelo próprio serviço de versões do macOS, um documento de cada vez, só na sua pasta pessoal e nunca no iCloud Drive. Verificado de novo logo antes: mesmo arquivo, mesmas versões. O documento em si fica. Não pode ser desfeito. | O app, como você |
| Arquivos restantes de atualização do macOS | `/System/Volumes/Data/macOS Install Data`, somente se for mais antigo que o sistema instalado. A pasta `Locked Files` permanece. | O auxiliar |
| Downloads incompletos de fundos de tela e protetores de tela | Arquivos `CFNetworkDownload_*.tmp` diretamente em `/private/var/folders/*/*/T/com.apple.idleassetsd` que não mudam há 3 dias. Só arquivos comuns: links e subpastas são recusados. | O auxiliar |
| Cópias que o macOS fez de um app ao verificá-lo | `/var/folders/…/X/<app>.code_sign_clone`, só quando ocupa espaço próprio (de uma versão anterior), com o app fechado e nada rodando a partir dela. | O app, como você |
| O registro do sistema | `/private/var/db/diagnostics` e `/private/var/db/uuidtext`, com o `log erase --all` e o `log erase --uuidtext` da própria Apple. | O auxiliar |
| Os símbolos para relatórios de falhas | Tudo o que está em `/System/Library/Caches/com.apple.coresymbolicationd`, a pasta fica; depois o `coresymbolicationd` é parado para o espaço voltar. O macOS recria o cache. | O auxiliar |
| O Lixo | Tudo o que está em `~/.Trash`. Um item bloqueado ou de outra conta fica. | O app, como você |
| Instantâneos locais do Time Machine | `tmutil deletelocalsnapshots <data>`, uma data por vez: todos menos o mais recente e o mais recente de um backup. Nunca durante um backup. | O app, como você |
| Backups num disco de backup do Time Machine | `tmutil delete`, os que você escolher, nunca o mais recente, num disco conectado que o Time Machine usa. Nunca durante um backup. | O auxiliar |
| Volumes do Docker que nenhum contêiner usa | `docker volume rm <nome>`, os que você escolher, um por vez, só num Docker já em execução neste Mac. Conferidos de novo logo antes: mesmo nome, mesma data de criação, ainda sem uso. Nunca `prune`, nunca forçado. Não pode ser desfeito. | O Docker |

O que esta seção lista é apagado de vez. Algumas páginas movem para o Lixo o que você escolhe, de onde você pode restaurar: Arquivos grandes e antigos, Arquivos duplicados, Fotos (imagens nas suas pastas; fotos e vídeos da biblioteca vão para Apagados, nas Fotos), Desinstalador, Atualizações (a versão antiga de um app), Verificação de malware e, em Dados do Sistema, os modelos de IA, o SDK do Android, os backups de iPhone e iPad, os anexos do Mail, as atualizações de iPhone e iPad, os vídeos antigos de fundo de tela e os navegadores de teste em Você escolhe, nas Ferramentas de IA. Caches, recursos do sistema e arquivos removíveis são recriados ou baixados de
novo quando necessário, e as cópias da nuvem são baixadas de novo quando você abre o arquivo.
Relatórios, histórico de versões, restos de atualização, o registro do sistema, itens do Lixo,
instantâneos e backups do Time Machine não voltam. Cada um desses itens pede
confirmação antes, exceto o botão **Liberar** dos caches de um único app.

### O que o Ebbly altera (Debloat)

Cada alteração é gravada primeiro em um diário, para poder ser desfeita com **Reativar tudo** ou
ativando o recurso de novo.

| Interruptor | O que muda | Feito por |
|---|---|---|
| Anúncios personalizados | `com.apple.AdLib`, chave `allowApplePersonalizedAdvertising` | O app, como você |
| Melhorar Siri e Ditado | `com.apple.assistant.support`, chave `Siri Data Sharing Opt-In Status` | O app, como você |
| Aviso de relatório de falhas | Uma substituição do launchd para `com.apple.DiagnosticsReporter` e `com.apple.ReportGPURestart` | O app, como você |
| Compartilhar análises com a Apple (versões finais do macOS) | `/Library/Application Support/CrashReporter/DiagnosticMessagesHistory.plist`, chaves `AutoSubmit` e `ThirdPartyDataSubmit` | O auxiliar |
| Siri AI, Inteligência Visual | Substituições de feature flags em `/Library/Preferences/FeatureFlags/Domain/` | O auxiliar |
| Rastreamento de travamentos (tailspin) | `tailspin disable` e, para desfazer, `tailspin enable` | O auxiliar |
| As políticas (seis; sete no macOS 26 e numa versão beta do macOS) | Um perfil de configuração, `com.alhusamia.ebbly.policies` (veja abaixo) | Você o aprova nos Ajustes do Sistema |

Essas alterações continuam no lugar se você apagar o app sem ativar os recursos de novo.

### Apple Intelligence

O interruptor **Apple Intelligence** altera a chave `Session Language` em
`com.apple.assistant.backedup`, que é o idioma da Siri. Com o interruptor desativado, a Siri recebe
um idioma diferente do idioma do sistema, e a sua voz da Siri (`Output Voice`) fica como está. O Ebbly
salva os dois em `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` e os
restaura quando você ativa o Apple Intelligence de novo ou se a alteração não fizer efeito. Se o
macOS mantiver os modelos depois que o interruptor for desativado, o Ebbly pode definir o idioma
como o do sistema e depois voltar, o que leva cerca de um minuto, para fazer o macOS liberá-los.
Com a sincronização da Siri com o iCloud ativada, essas alterações também chegam aos seus outros
dispositivos na mesma Conta Apple. O Ebbly não consegue desativar essa sincronização. Ele diz
onde você pode fazer isso.

### Permissões

O macOS cuida de cada pedido, então o Ebbly nunca vê a sua senha.

| Permissão | Onde | Para que o Ebbly a usa |
|---|---|---|
| Acesso Total ao Disco | Ajustes do Sistema > Privacidade e Segurança | Medir pastas que o macOS protege e ler o estado do Apple Intelligence, e ler os arquivos que a Verificação de malware confere, e reduzir o índice do Mail, e ler o histórico e os cookies dos navegadores e os bancos de dados de permissões, e listar os backups de iPhone e iPad e os anexos do Mail |
| Auxiliar do Ebbly | Ajustes do Sistema > Geral > Itens de Início e Extensões | As operações abaixo |
| Perfil de configuração | Ajustes do Sistema > Geral > Gerenciamento de Dispositivo | Somente quando você desativa uma política do Debloat |
| Notificações | O macOS pergunta | Avisar você de que algo terminou |

### Verificação de malware

A Verificação de malware lê as regras do XProtect da Apple, em `/private/var/protected/xprotect/XProtect.bundle` ou em `/Library/Apple/System/Library/CoreServices/XProtect.bundle`, e nunca as altera. Com a libyara (BSD de 3 cláusulas, veja o [NOTICE](NOTICE)), compara essas regras com os arquivos dos lugares que confere, em um processo separado, `MacSpaceCli yara-scan`: o app envia a ele os arquivos de regras e uma lista de arquivos, e ele responde com as correspondências. Os arquivos são uma entrada não confiável, então uma falha ou um tempo esgotado ali encerra só esse processo e conta como uma verificação que falhou, nunca como "nenhuma correspondência". O processo abre cada arquivo sem seguir links (`O_NOFOLLOW`), lê só arquivos comuns, ignora os de mais de 100 MB e os que não estão neste Mac, e nunca executa, abre em um app nem altera um arquivo. Nem o processo nem o módulo fazem conexões de rede. Durante uma verificação, o app guarda uma cópia dos arquivos de regras em `~/Library/Caches/com.alhusamia.ebbly.malwarescan/rules/`, apagada depois, para que uma verificação nunca misture duas versões das regras. Tudo roda com a sua conta de usuário, não com o auxiliar. **Mover para o Lixo** move uma correspondência para o Lixo, como você, só depois de você confirmar e de conferir o arquivo de novo: um app é movido inteiro depois de fechar (nunca à força), e um item em segundo plano (um dos seus agentes em segundo plano) é desativado antes. O que só o root pode mover fica marcado e é deixado em paz.

A **Proteção em tempo real** vem desligada. Com ela ligada, o Ebbly aberto (também na barra de menus) e o Acesso Total ao Disco concedido, o módulo abre um `FSEventStream` (uma API pública do macOS, eventos por arquivo) em `~/Downloads`, `~/Desktop`, `/Applications` e `~/Applications`. Nada consulta as pastas de tempos em tempos, e ela não funciona com o Ebbly fechado. Um arquivo novo ou alterado entra na fila só pelo nome e é verificado quando seu tamanho e sua data ficam iguais por 5 segundos (downloads parciais esperam até serem renomeados e são descartados após uma hora sem mudança); dentro de um app só os arquivos executáveis são verificados, e uma pasta movida para lá é percorrida, exceto pastas chamadas `.git`, `node_modules`, `.build`, `DerivedData`, `Pods` e `.venv`, que só uma verificação lê. A fila vai ao mesmo processo `MacSpaceCli yara-scan` a cada 15 segundos, e só quando há algo na fila, com os mesmos limites, uma cópia das regras feita da mesma forma e as mesmas regras sobre links e marcadores que uma verificação. Uma correspondência aparece com **Mover para o Lixo** e uma notificação e nunca é movida automaticamente. O Ebbly não consegue impedir a abertura de um arquivo: isso exigiria uma extensão de segurança de endpoint que o Ebbly não tem, e o XProtect do próprio macOS já faz isso quando um arquivo baixado é aberto pela primeira vez. Se o app e o módulo deixarem de agendá-la por 30 minutos (o módulo foi desligado), o observador para no próximo evento de arquivo depois disso. Não faz conexões de rede.

### Atividade de rede

A Atividade de rede executa `/usr/bin/nettop`, uma ferramenta que o macOS inclui, com a sua conta de usuário e argumentos fixos (`-n -x -J state,bytes_in,bytes_out`, com `-L 1` para uma leitura e `-L 0 -s 2` durante a gravação), e lê o texto que ela escreve. Não precisa de permissão e não usa o auxiliar. Não faz conexões de rede nem usa nenhuma API de rede: o dono de um endereço vem da lista dentro do app (`IPOwners.bin`), nunca de uma consulta. Ela mesma nunca bloqueia nem altera uma conexão (o botão Bloquear de uma linha pede isso ao Firewall); só o **Encerrar** em Portas abertas termina conexões, ao encerrar o programa que as mantém. O histórico é um conjunto de arquivos em `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` (7 dias, no máximo 20 MB), gravados só pelo app Ebbly. O `MacSpaceCli` pode ler as conexões do momento, mas nunca inicia uma gravação nem apaga o histórico. Desativar a gravação, ou o módulo, encerra o processo `nettop` e apaga o histórico, e sair do Ebbly encerra o processo.

**Portas abertas** é lida com a sua conta de usuário pela interface de processos do macOS (`libproc`), sem o auxiliar, e só para os programas da sua conta. **Encerrar** só age depois que você confirma. Um app recebe o pedido normal de encerrar, então pode pedir que você salve; qualquer outro programa recebe o sinal `SIGTERM`, nunca `SIGKILL`. Logo antes, o Ebbly verifica se o número do processo ainda pertence ao mesmo programa, pela hora de início e pelo lugar no disco. Ele recusa os programas da Apple, os processos de outros usuários, os do próprio Ebbly e qualquer programa que não consiga identificar. Depois, olha de novo e avisa se o programa ainda está em execução ou foi iniciado outra vez. O `MacSpaceCli` pode listar as portas, mas não encerra nada.

### Firewall

O Firewall bloqueia os endereços e intervalos que você escolhe para todos os apps, pelo filtro de pacotes do macOS, com o auxiliar. O auxiliar executa `/sbin/pfctl` com argumentos fixos, e só na âncora `com.apple/ebbly`: carrega ali as suas regras (`block return out quick`, para que uma conexão de saída seja recusada na hora, e `block drop in quick` para novas conexões de entrada, UDP e ping, para que sejam descartados; a própria recusa ainda chega ao app), lê o estado do filtro e esvazia a própria âncora. Os endereços chegam de quem chama como texto que o auxiliar verifica e escreve sozinho; nenhum texto de regra vem de quem chama. Ele liga o filtro de pacotes com `pfctl -E`, que conta quantos programas o pediram, guarda o número que essa chamada devolve (um token) e devolve só o seu próprio token com `pfctl -X`. Nunca executa `pfctl -d`, que desligaria o filtro para todos os outros programas que o usam, e nunca mexe em `/etc/pf.conf` nem em outra âncora. Roda como root.

O que o auxiliar recusa: tudo o que não for um endereço ou intervalo IPv4 ou IPv6; um intervalo maior que /16 (IPv4) ou /32 (IPv6); a sua própria rede (loopback, link-local, intervalos privados, o intervalo compartilhado 100.64.0.0/10, multicast e os endereços não especificados); e mais de 1.000 entradas. O módulo também recusa os endereços do GitHub, de onde vêm as atualizações do Ebbly, e avisa antes de bloquear endereços de donos que atendem muitos sites (Amazon, Cloudflare, Google, Akamai, Fastly, Apple, Microsoft).

A lista é `/Library/Application Support/com.alhusamia.ebbly/firewall.json`, de propriedade do root, legível só pelo root (modo 0600) e gravada só pelo auxiliar, uma alteração de cada vez. A lista guarda também o token do filtro e a hora em que o Mac iniciou pela última vez; um token de outra inicialização é ignorado. Uma lista que o auxiliar não consegue ler é guardada à parte com outro nome e nunca é substituída em silêncio. Nada é enviado a lugar nenhum. O macOS esquece as regras a cada reinicialização, por isso o auxiliar inicia junto com o Mac (`RunAtLoad`) e carrega a lista de novo. O app Ebbly é a única parte que altera o bloqueio (ele o pausa quando você desativa o módulo, a lista fica, e o aplica quando você ativa o módulo); o `MacSpaceCli` não. O próprio auxiliar aceita essas operações de qualquer cliente que cumpra o seu requisito de assinatura, se a conta for de administrador; por isso alterar a lista exige uma conta de administrador.

Limites: o bloqueio vale para o tráfego deste Mac e nada diz sobre outros aparelhos. Se o Ebbly for apagado, as regras ficam até a próxima reinicialização e a lista continua no disco; remova os bloqueios no Firewall antes (veja o [README](README.pt-BR.md#desinstalação)). Se o app for forçado a encerrar logo depois de você desativar o módulo, num momento em que o auxiliar não respondeu, o bloqueio pode continuar ligado até você ativar e desativar o módulo de novo.

As regras por app são uma segunda parte do Firewall. Enquanto **Bloquear apps** está desativado, ou numa versão sem esse botão, elas só observam: uma regra de bloqueio não bloqueia nenhuma conexão, e a Atividade de rede marca como **Bloquearia** as conexões que ela teria bloqueado. Quando você ativa **Bloquear apps**, o macOS pede que você permita a extensão de rede do Ebbly, um filtro de conteúdo que o macOS executa como root. A cada nova conexão, o macOS informa a ela qual app a abre e para qual endereço e porta, e a extensão compara isso com suas regras e deixa a conexão passar ou a recusa. Ela não olha o que uma conexão transporta, não altera nada nela e não guarda nenhuma lista: seus registros dizem apenas quando ela começou e parou e quantas conexões viu e bloqueou. Ela deixa tudo passar quando não consegue ler as regras e nunca bloqueia o que o próprio Mac precisa para estar online. Se a extensão falhar, o macOS a inicia de novo, geralmente em segundos; até lá, os apps bloqueados podem se conectar e, por um momento, outros apps podem não conseguir. Ativar o bloqueio, e uma atualização do Ebbly enquanto ele está ativo, pode interromper conexões abertas. Remover o Ebbly retira o filtro e a extensão; o macOS apaga o arquivo da extensão na próxima reinicialização. As regras, os perfis e seus ajustes ficam em `/Library/Application Support/com.alhusamia.ebbly/rules.json`, de propriedade do root, modo 0600, numa pasta que só o root pode gravar, e são gravados apenas pelo helper, de forma atômica e nunca através de um link; um arquivo que o helper não consegue ler é renomeado (`rules.json.unreadable-<data>`) e nunca substituído em silêncio. Três operações o atendem: `rules.state` (somente leitura), `rules.change` (uma mudança por vez) e `rules.import` (confere o arquivo entrada por entrada, e um arquivo ruim não muda nada). Mudar ou importar regras exige uma conta de administrador. O app lê as regras para julgar as conexões, mas não grava o arquivo. Os apps novos (no máximo 200) e as contagens diárias de conexões que uma regra teria bloqueado ficam em `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json`, na sua própria pasta Caches, com um arquivo de trava; um app sai da lista quando uma regra o decide. **Exportar…** grava `Ebbly rules <data>.json` em Downloads. Nada sai do seu Mac.

O que **Bloquear apps** não consegue fazer:

- **Não é proteção contra malware.** Um software com direitos de administrador pode mudar as regras ou desligar o filtro.
- **Julga as novas conexões que saem.** Uma regra adicionada ou alterada vale em cerca de dois segundos. Uma conexão que já está aberta continua até terminar, e as conexões que outros aparelhos abrem com o seu Mac não são julgadas.
- **Barra o app, não o que outros fazem por ele.** Um download em segundo plano que o macOS faz para um app bloqueado também é bloqueado, mas uma página que o app abre no navegador é uma conexão do navegador.
- **Um app bloqueado ainda pode consultar nomes.** O serviço da Apple para isso, e os poucos outros de que o Mac precisa para estar online (certificados, hora, Wi-Fi), nunca são bloqueados. Quem opera o seu servidor DNS pode ver os nomes.
- **O outro lado pode notar uma tentativa.** Uma conexão bloqueada pode ficar aberta por alguns milésimos de segundo antes de ser recusada. No nosso teste em um Mac ocupado (30 de dezembro de 2026), um programa bloqueado tentou 2.293 vezes e nenhum dado passou, mas um servidor ainda pode ver que o seu endereço se conectou.
- **Outros firewalls também contam.** Com outro ativado, um app só se conecta se os dois permitirem. Isso foi testado com outro firewall ativado. Ainda não testado: uma VPN, a troca de rede Wi-Fi, um repouso longo e o macOS 26.

### Extensões

As Extensões leem o registro de extensões do macOS com `pluginkit -mAv`, as pastas de extensões dos navegadores da família Chrome e as pastas de plug-ins em `~/Library` e `/Library`, somente leitura. Não precisam de permissão nem usam o auxiliar: tudo roda como você, sem senha. Mudam duas coisas. Uma é o ajuste de ligar e desligar, por usuário, de uma extensão de app (`pluginkit -e use` ou `-e ignore`, o mesmo ajuste que os Ajustes do Sistema usam; ligar sempre usa `use`). A outra são seus próprios plug-ins em `~/Library`, que ela move para o Lixo, recusando tudo o que não estiver diretamente dentro de uma pasta de plug-ins conhecida ou que seja um link. Nunca remove as extensões de um navegador (isso é feito no navegador), nunca altera plug-ins compartilhados em `/Library` (só os mostra no Finder) e nunca mexe em extensões do kernel ou do sistema. Os pacotes da própria Apple ficam ocultos na página.

### Saúde

A Saúde lê como o Mac está com chamadas ao macOS e duas ferramentas incluídas nele: `ps` (os programas que usam o processador) e `system_profiler SPPowerDataType` (a condição e a capacidade máxima da bateria, no máximo uma vez a cada 10 minutos). Lê a memória, o swap, a carga do processador, a bateria e o nível de calor diretamente do macOS, e não lê arquivos, tráfego de rede nem dados privados de nenhum app. Para os gráficos ao vivo, também lê a carga dos gráficos, a energia que o Mac consome e os contadores de bytes do próprio macOS para cada conexão de rede e disco: totais, nunca conteúdo nem endereços. O macOS não tem uma chamada pública para a temperatura do chip, então o Ebbly procura pelo nome as funções da própria Apple (`IOHIDEventSystemClient`); sem elas, não mostra a temperatura. Não precisa de nenhuma permissão nem usa o assistente: tudo roda como você. Enquanto a página Saúde ou o painel da barra de menus está aberto, lê os números dos gráficos ao vivo uma vez por segundo e os apps mais ativos a cada 3 segundos. Mede o processador e os apps mais ativos uma vez por minuto enquanto a janela do Ebbly está aberta (a cada 10 minutos quando outro app está à frente) e uma vez quando o Ebbly abre. A verificação do Início faz uma leitura leve: pressão da memória, bateria, calor e quando o Mac foi iniciado, sem amostra do processador e sem `ps`. Enquanto o ícone aparece na barra de menus, também faz a leitura dos gráficos a cada 5 segundos com o painel fechado, mas não enquanto a tela está desligada; desativar Saúde em Ajustes > Módulos interrompe isso. Só lê mais em segundo plano para os avisos e o número da barra de menus que você ativar (veja [PRIVACY.pt-BR.md](PRIVACY.pt-BR.md)). Não altera nada, não guarda nada no disco e não envia nada a lugar nenhum. Não tem botão Reiniciar; depois de 14 dias, sugere reiniciar pelo menu Apple.

### O auxiliar privilegiado

O auxiliar é um daemon de inicialização (launch daemon), `com.alhusamia.ebbly.helper`, registrado no macOS
de dentro do app. O launchd o inicia quando o Ebbly pede alguma coisa e quando o Mac liga, para que o Firewall carregue a lista de novo. Ele roda como root e só
aceita uma conexão de um programa que satisfaça este requisito de assinatura de código, que o macOS
confere:

```
anchor apple generic and identifier "com.alhusamia.ebbly.app"
and certificate leaf[subject.OU] = "<the developer's team ID>"
```

Ele se recusa a iniciar sem um requisito. Só executa operações nomeadas que estão embutidas nele.
Quem o chama não consegue enviar comandos a ele. Quando o app é substituído por uma atualização, o
auxiliar percebe e se encerra para que o novo comece.

| Operação | O que faz | Limites |
|---|---|---|
| `systemdata.measure` | Tamanhos de pastas | Somente leitura. Apenas em `/private/var`, `/private/tmp`, `/Library`, `/System/Library`, na raiz do volume Data e em `/opt`, nunca em uma pasta pessoal. Tamanhos, nunca conteúdo. |
| `systemdata.versions.delete` | Apaga o histórico de versões de documentos | Primeiro para o `revisiond` ou, se o macOS recusar, o pausa. Apaga o conteúdo do armazenamento, não a pasta, e depois inicia o `revisiond` de novo. Se não conseguir pará-lo, não apaga nada. |
| `systemdata.staged-update.delete` | Apaga os arquivos restantes de atualização | Somente se a pasta for mais antiga que o sistema instalado. Mantém `Locked Files`. |
| `systemdata.wallpaper-downloads.delete` | Apaga os downloads incompletos de fundos de tela e protetores de tela | Não recebe caminho: encontra `/private/var/folders/*/*/T/com.apple.idleassetsd` sozinho, sem seguir links. Apaga só arquivos comuns chamados `CFNetworkDownload_*.tmp` diretamente na pasta, que não mudam há 3 dias. |
| `systemdata.unified-log.erase` | Apaga o registro do sistema | Não recebe argumentos. Só executa o `/usr/bin/log erase --all` da Apple e depois `log erase --uuidtext`. |
| `systemdata.symbolication-cache.delete` | Apaga os símbolos para relatórios de falhas | Não recebe argumentos. Só `/System/Library/Caches/com.apple.coresymbolicationd`, aberta sem seguir links; apaga o que há nela, nunca a pasta, e depois para o `coresymbolicationd` (`kill -TERM`, `-KILL` após 5 segundos). |
| `timemachine.backups.delete` | Apaga backups de um disco de backup do Time Machine | Só num disco que o Time Machine lista como conectado, só datas que ele mesmo encontra lá, nunca o backup mais recente, nunca durante um backup ou quando isso não se sabe. Executa `/usr/bin/tmutil delete`. |
| `debloat.status`, `.apply`, `.revert` | Lê, desativa e ativa itens do Debloat | Somente identificadores de controle, do catálogo embutido. Nada além disso. |
| `debloat.removeProfile` | Remove um perfil do Ebbly | Somente os identificadores `com.alhusamia.ebbly.policies` e `com.alhusamia.ebbly.policies.…`. Qualquer outro perfil é recusado. |
| `siri.orphan-subscriptions.plan`, `.execute` | Encontra e remove as assinaturas do Apple Intelligence de contas que não existem mais | Antes faz backup do banco de dados em `/Library/Application Support/Ebbly/backups/`, altera-o em uma única transação, mexe apenas em linhas que não correspondem a nenhuma conta local e recusa se a lista de contas parecer errada. A página Siri e Apple Intelligence a executa com o botão Liberar de uma conta apagada, depois que você confirma. |
| `startupitems.record` | Lê o registro de itens em segundo plano do macOS para os Itens de inicialização | Somente leitura. Executa `/usr/bin/sfltool dumpbtm` (como root não pede senha; como usuário pede toda vez) e devolve só o bloco da conta que pediu. |
| `firewall.state` | Lê a lista do Firewall e se o filtro de pacotes a está aplicando | Somente leitura. Executa `/sbin/pfctl` com argumentos fixos para ler o estado do filtro, suas regras em `com.apple/ebbly` e a tabela dessa âncora. |
| `firewall.block`, `.unblock`, `.reapply`, `.pause` | Adiciona ou remove um endereço, carrega de novo a lista salva ou pausa o bloqueio | O app Ebbly é a única parte que altera o bloqueio; o `MacSpaceCli` não. O auxiliar aceita essas operações de qualquer cliente que cumpra o seu requisito de assinatura, se a conta for de administrador. Veja a seção Firewall acima. |
| `rules.state` | Lê as regras, os perfis e seus ajustes | Somente leitura. Veja a seção do Firewall acima. |
| `rules.change`, `rules.import` | Muda as regras uma de cada vez, ou as substitui por um arquivo que você exportou | Grava apenas `rules.json`. `rules.import` confere o arquivo entrada por entrada e um arquivo ruim não muda nada. O helper aceita essas operações de qualquer cliente que cumpra seu requisito de assinatura, se a conta for de administrador. |
| `maintenance.flushDNS` | Limpa o cache DNS | Não recebe argumentos (qualquer um é recusado). Executa apenas `/usr/bin/dscacheutil -flushcache` e depois `/usr/bin/killall -HUP mDNSResponder`. O helper só a aceita se a conta for de administrador. |
| `maintenance.reindexSpotlight` | Recria o índice do Spotlight | Não recebe argumentos (qualquer um é recusado). Executa apenas `/usr/bin/mdutil -E /`. O helper só a aceita se a conta for de administrador. |
| `removal.files.delete` | Apaga os arquivos do Ebbly em `/Library`, só para **Remover o Ebbly** | Não recebe nenhum caminho. Só arquivos com os nomes exatos que o Ebbly lhes dá, nas suas duas pastas, de propriedade do root, nunca através de um link; todo o resto fica. Recusa enquanto uma alteração feita pelo Debloat como root ainda está em vigor, a menos que você tenha escolhido manter as alterações. O auxiliar só a aceita se a conta for de administrador. |
| `helper.ping` | Responde, para que o app saiba que o auxiliar está ativo | Nenhum |

A ferramenta de linha de comando do app, `MacSpaceCli`, dentro do pacote do app, é assinada pela mesma
equipe, mas o auxiliar de uma versão publicada não a aceita: o auxiliar só fala com o app. Assim a
ferramenta não executa nada como root, e nada roda como root sem as confirmações do app. `MacSpaceCli
helper` só lê se o auxiliar está registrado. Executar ações dos módulos pela linha de comando, e um
auxiliar que aceita a ferramenta para isso, existem só nas versões de desenvolvimento.

### O perfil de configuração

As políticas do Debloat são ajustes que só um perfil de configuração consegue impor. O Ebbly
monta um perfil, `com.alhusamia.ebbly.policies` (exibido como **Ebbly: policies**, organização
"Ebbly"), com todas as políticas que você desativou. Ele abre o perfil, e você o aprova em
Ajustes do Sistema > Geral > Gerenciamento de Dispositivo. Aprová-lo substitui o anterior. Ele não
é marcado como impossível de remover. Ativar de novo a última política o remove, por meio do
auxiliar, sem nada para aprovar. Você também pode removê-lo por conta própria nos Ajustes do
Sistema.

### Assinatura de código e atualizações

A partir da versão 1.11.0, o Ebbly é assinado com o Developer ID do desenvolvedor (equipe
`RVS8VP979M`), com o hardened runtime, e notarizado pela Apple: a Apple verificou se o app e a imagem
de disco contêm malware conhecido. Os componentes do próprio Sparkle são assinados com a mesma
identidade. As versões até a 1.10.0 têm outro certificado (equipe `68DUH8F9W4`) e não são notarizadas.

As atualizações também são assinadas com uma chave EdDSA. A metade pública dela está dentro do
Ebbly (`SUPublicEDKey`), e o Sparkle confere cada download com ela antes de instalar. A metade
privada dessa chave e a identidade de assinatura não estão neste repositório. Uma cópia do Ebbly
compilada sem a chave pública nunca busca atualizações.

## Verifique um download

Coloque `Ebbly-x.y.z.dmg` e `Ebbly-x.y.z.dmg.sha256` na mesma pasta:

```bash
shasum -a 256 -c Ebbly-x.y.z.dmg.sha256
```

Depois, quando você tiver arrastado o Ebbly para Aplicativos:

```bash
codesign -dv --verbose=4 /Applications/Ebbly.app
codesign --verify --deep --strict --verbose=2 /Applications/Ebbly.app
```

Você deve ver `Authority=Developer ID Application: Yazan Alhusamia (RVS8VP979M)`,
`TeamIdentifier=RVS8VP979M` e o sinalizador `runtime`. O `spctl -a -vv /Applications/Ebbly.app` diz
`accepted` e `source=Notarized Developer ID`.

## Desinstalar por completo

No Ebbly, **Ajustes > Geral > Remover o Ebbly** restaura o que o Ebbly mudou e remove o auxiliar, os arquivos
e o app; antes, mostra o que fica. Para fazer à mão, os passos completos estão no
[README](README.pt-BR.md#desinstalação). Em resumo:

1. Em **Debloat**, clique em **Reativar tudo**. Isso remove as substituições e o perfil que ele criou.
2. Se o perfil **Ebbly: policies** ainda estiver em Ajustes do Sistema > Geral > Gerenciamento de
   Dispositivo, remova-o.
3. Encerre o Ebbly. Desative-o em Ajustes do Sistema > Geral > Itens de Início e Extensões ou
   execute `/Applications/Ebbly.app/Contents/MacOS/MacSpaceCli helper --unregister`.
4. Remova o app: arraste o **Ebbly** para o Lixo.
5. Remova os dados e as preferências:
   ```bash
   rm -rf ~/Library/Application\ Support/Ebbly ~/Library/Logs/Ebbly ~/Library/Caches/com.alhusamia.ebbly.app
   defaults delete com.alhusamia.ebbly.app
   sudo rm -rf /Library/Application\ Support/Ebbly
   ```
6. Remova o Ebbly de Ajustes do Sistema > Privacidade e Segurança > Acesso Total ao Disco.
