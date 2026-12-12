# GabDroid — Gerenciador e Emulador de Máquinas Virtuais Android para Windows

> **Status honesto do projeto (v0.1.0 — Etapa 1 e 2):** gerenciador/orquestrador de máquinas virtuais Android reais, baseado no motor oficial do Google (Android Emulator + QEMU + WHPX). **Não** é um simulador de interface e **não** inclui um hipervisor próprio escrito do zero. O que está implementado e o que ainda é plano estão listados explicitamente abaixo e em `docs/ROADMAP.md`.

## O que é o GabDroid

O GabDroid é um aplicativo Windows que permite criar, configurar, iniciar, parar e gerenciar máquinas virtuais Android independentes — cada uma com seu próprio armazenamento, dados e estado — usando o motor de virtualização oficial do Android com aceleração de hardware (WHPX).

Inspiração: o conceito do [AEmulator para Android](https://github.com/uxazu/AEmulator) (importar firmware e executar sistemas Android reais em ambientes isolados), adaptado para Windows com a arquitetura oficial do Google.

## Arquitetura escolhida (resumo)

| Camada | Tecnologia | Motivo |
|---|---|---|
| **Motor de VM** | Google Android Emulator (`emulator.exe`, baseado em QEMU) + **WHPX** (Windows Hypervisor Platform) | É a via oficial e suportada no Windows 10/11 com aceleração de hardware. HAXM está depreciado e o driver AEHD será descontinuado em 31/12/2026. Ver `docs/ARQUITETURA.md`. |
| **Núcleo (lógica)** | **.NET 8 / C#** — `GabDroid.Core` | Nativo no Windows, tipado, testável, sem dependência de navegador. |
| **Interface** | **WinUI 3** (Windows App SDK) — `GabDroid.App` | UI nativa Windows 10 1809+ / Windows 11, padrão Fluent, MVVM. |
| **Automação / testes** | `GabDroid.Cli` + testes xUnit | Permite validar todo o núcleo sem abrir a GUI. |
| **Controle do Android** | `adb` (platform-tools) + `avdmanager`/`sdkmanager` (cmdline-tools) | Via oficial para instalar APKs, ler logs (`logcat`), listar AVDs e gerenciar imagens. |

Detalhes completos, alternativas avaliadas e justificativas: [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md).

## O que está IMPLEMENTADO nesta entrega

- [x] Modelo de configuração de VM: nome, imagem de sistema, arquitetura (`x86_64` / `arm64-v8a`), RAM, armazenamento (SD card), resolução e perfil de hardware.
- [x] Validação de configuração (regras reais: limites de RAM/armazenamento, nomes válidos, combinações arquitetura × imagem).
- [x] Detecção do Android SDK no Windows (`ANDROID_HOME`, `ANDROID_SDK_ROOT`, caminhos padrão).
- [x] Listagem e análise (parser) de AVDs existentes (`avdmanager list avd`).
- [x] Construção de comandos reais: criar AVD, iniciar emulador (com/sem janela), excluir AVD, instalar APK (`adb install`), coletar logs (`adb logcat`).
- [x] Gerenciador de processos: iniciar/parar emuladores e acompanhar estado (parado / iniciando / em execução / erro).
- [x] Persistência local em JSON das configurações de VM.
- [x] Interface WinUI 3 com páginas: Dashboard (lista de VMs), Criar VM (assistente), Detalhes da VM, Imagens de sistema, Logs e Configurações — ligadas ao núcleo via MVVM.
- [x] CLI (`GabDroid.Cli`) para testar o núcleo sem GUI.
- [x] Testes unitários (xUnit) para validação, construção de comandos e parser de AVDs.
- [x] Documentação: arquitetura, instalação no Windows, roadmap e guia do desenvolvedor.

## O que NÃO está implementado (não inventado)

- [ ] Hipervisor próprio / kernel Android customizado (fora do escopo: o GabDroid usa o motor oficial).
- [ ] Importação de firmware no formato do AEmulator (ZIP de recovery, Odin `.tar.md5`, factory image Google, `system.img` bruto) — requer estudo separado de particionamento e boot; está no roadmap como Etapa 4, **não** funciona ainda.
- [ ] Pausar/retomar VM via snapshot do QEMU (`pause`/`resume` do console do emulador) — o console do emulador suporta, mas a automação completa via GUI ainda não foi implementada; parar/iniciar funciona.
- [ ] Reinício automático com detecção de boot completo (`sys.boot_completed`) — o núcleo expõe o comando, a UI ainda não mostra o progresso de boot.
- [ ] Instalação de imagens de sistema pela GUI (download via `sdkmanager`) — o núcleo constrói o comando; o download pela interface está no roadmap.
- [ ] Sincronização de pastas, gravação de tela e atalhos avançados.

> Regra do projeto: nada é anunciado como funcional sem estar implementado e testado. Ver `docs/ROADMAP.md`.

## Estado da validação (2026-12-11)

Validado com .NET 8.0.428 em ambiente Linux:

- ✅ `GabDroid.Core` e `GabDroid.Cli` compilam sem erros nem avisos.
- ✅ **27/27 testes xUnit passando** (`dotnet test`).
- ✅ CLI responde corretamente (`sdk-info`, `validate`, `list-avds`), com falha graciosa quando o SDK não existe.

Ainda **precisa ser validado no Windows** (não é possível neste ambiente):

- ⏳ Compilação e execução da GUI WinUI 3 (`GabDroid.App`).
- ⏳ Criação real de AVD, boot do emulador, logcat e instalação de APK com SDK + WHPX.

## Pré-requisitos (Windows)

1. **Windows 10 versão 1803+ ou Windows 11** (x64 ou ARM64), com virtualização ativada na BIOS/UEFI (VT-x/EPT em Intel, SVM em AMD).
2. **Recurso Windows Hypervisor Platform (WHPX)** ativado: *Configurações → Aplicativos → Recursos opcionais* ou `DISM /online /Enable-Feature /FeatureName:HypervisorPlatform /All` + reiniciar.
3. **.NET 8 SDK** (para compilar) e **Windows App SDK / WinUI 3** (via NuGet, restaurado automaticamente).
4. **Android SDK Command-Line Tools**: `platform-tools` (adb), `emulator`, `cmdline-tools;latest` (avdmanager/sdkmanager) e ao menos uma imagem de sistema (ex.: `system-images;android-34;google_apis;x86_64`).

Guia passo a passo: [`docs/INSTALACAO_WINDOWS.md`](docs/INSTALACAO_WINDOWS.md).

## Como compilar e executar (Windows)

```powershell
# Na raiz do repositório
dotnet restore GabDroid.sln
dotnet build GabDroid.sln -c Release

# Testes do núcleo
dotnet test tests\GabDroid.Core.Tests\GabDroid.Core.Tests.csproj

# CLI (sem GUI) — lista AVDs detectados
dotnet run --project src\GabDroid.Cli -- list-avds

# Aplicativo (GUI WinUI 3)
dotnet run --project src\GabDroid.App
```

## Estrutura do repositório

```
GabDroid/
├── GabDroid.sln
├── README.md
├── docs/
│   ├── ARQUITETURA.md          # decisão técnica e justificativas
│   ├── ROADMAP.md              # etapas, implementado vs. planejado
│   ├── INSTALACAO_WINDOWS.md   # pré-requisitos e instalação
│   └── GUIA_DESENVOLVEDOR.md   # como desenvolver e testar
├── src/
│   ├── GabDroid.Core/          # modelos, serviços, validação, comandos
│   ├── GabDroid.App/           # WinUI 3 (XAML + ViewModels MVVM)
│   └── GabDroid.Cli/           # console para automação/testes
└── tests/
    └── GabDroid.Core.Tests/    # testes xUnit do núcleo
```

## Licença e avisos

- Android, Android Emulator, AVD, adb e as imagens de sistema são marcas/produtos do Google. O GabDroid é um projeto independente de orquestração e não é afiliado ao Google.
- Execute apenas imagens de sistema e APKs de fontes confiáveis. Máquinas virtuais Android têm acesso à rede do host conforme configuração do emulador.

---

*Documentação completa em `docs/`. Última atualização: Etapa 1–2 (núcleo + interface base).*
