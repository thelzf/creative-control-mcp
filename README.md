# Creative Control MCP

Servidor MCP local, com foco em Windows, para permitir que um agente de IA inspecione, planeje e execute fluxos controlados em aplicativos criativos.

O projeto foi pensado para você conversar com o GPT e pedir ações em ferramentas como Photoshop, Blender, Godot, Unreal Engine, Premiere Pro, After Effects, Lightroom, Sony Vegas, Cinema 4D, 3ds Max, AutoCAD e Adobe Audition.

> **Status:** arquitetura definida; implementação do gateway e dos adaptadores começa na Fase 1.

## O que o projeto fará

```text
Você conversa com o GPT
          |
          v
Creative Control MCP
   |      |       |
Photoshop Blender  Godot/Unreal ...
```

O servidor terá um ponto de entrada MCP e adaptadores independentes para cada aplicativo. O adaptador usará, nesta ordem, a integração mais confiável disponível:

1. API oficial, plugin ou sistema de scripts do aplicativo.
2. Arquivos do projeto, CLI ou processo headless.
3. Automação de interface do Windows para ações que não tenham uma integração melhor.

## Especialistas

Os especialistas serão perfis reutilizáveis, e não processos separados. Cada perfil terá instruções de domínio, ferramentas preferidas, restrições, checklist e regras de verificação.

Exemplos planejados:

- **Photoshop:** fotografia digital, desenho, retoque, composição, banners, marketing e assets para jogos.
- **Lightroom:** RAW, catálogos, tratamento em lote, cor e exportação.
- **Premiere Pro e Sony Vegas:** vlog, cinema, VFX, sincronização, transições, chroma key, cor e legendas.
- **After Effects:** motion design, composição, VFX, tracking, keying e animação.
- **Audition:** limpeza de diálogo, sound design, mixagem, masterização e sincronização.
- **Blender, Cinema 4D e 3ds Max:** modelagem, topologia, UV, texturas, materiais, iluminação, rigging, animação e renderização.
- **AutoCAD:** desenho 2D, layers, blocos, documentação técnica e CAD 3D.
- **Godot e Unreal Engine:** gameplay, fases, UI, física, shaders, animação, otimização, build e publicação.

## Biblioteca de estilo visual

O projeto terá uma biblioteca para analisar referências visuais fornecidas pelo usuário. Ela poderá catalogar imagens, extrair características de cor, composição, iluminação, traço, textura e acabamento, e gerar um perfil visual por projeto.

Esse mecanismo funciona como **referência consultável** durante o trabalho. Ele não treina automaticamente o GPT nem transforma imagens de terceiros em propriedade do usuário. A biblioteca deve priorizar artes próprias ou devidamente licenciadas.

Exemplo de uso planejado:

> “Crie um personagem novo usando o perfil visual da biblioteca `city-hall-game`, mantendo a paleta roxa, iluminação dramática e acabamento de pôster.”

## Modos de operação

- `inspect`: apenas leitura de estado, projetos e metadados.
- `plan`: cria um plano sem executar alterações.
- `preview`: mostra o que seria alterado, sem modificar arquivos ou aplicativos.
- `execute`: executa somente um plano aprovado.

A confirmação será obrigatória para apagar, sobrescrever, exportar, renderizar, publicar, migrar projetos ou agir fora da pasta de trabalho aprovada.

## Ferramentas MCP planejadas

- `list_apps`
- `inspect_app`
- `list_specialists`
- `select_specialist`
- `inspect_workspace`
- `plan_workflow`
- `preview_workflow`
- `execute_workflow`
- `verify_workflow`
- `get_execution_log`

## Fases de desenvolvimento

### Fase 1: gateway

- Servidor MCP Python via stdio.
- Interfaces de adaptadores e especialistas.
- Registro JSON de aplicativos e perfis.
- Limites de workspace, confirmação, modos de operação e auditoria.
- Adaptadores simulados e testes automatizados.

### Fase 2: primeiros aplicativos

Photoshop, Blender, Godot e Unreal Engine. Essa fase cobre a criação de artes, assets 3D e desenvolvimento do jogo.

### Fase 3: mídia

Premiere Pro, After Effects, Audition, Lightroom e Sony Vegas.

### Fase 4: CAD e 3D adicional

Cinema 4D, 3ds Max e AutoCAD.

## Segurança

- O servidor não instala aplicativos comerciais nem ignora licenças, logins ou prompts de segurança.
- Credenciais e dados de licença não entram nas respostas nem nos logs.
- Alterações destrutivas exigem confirmação explícita.
- Cada execução registra aplicativo, especialista, ação, arquivos de entrada e saída, horário, confirmação e verificação.
- A integração real só será marcada como verificada após um teste local com um projeto de exemplo.

## Estado atual

Neste primeiro marco estão prontos:

- especificação da arquitetura;
- definição dos adaptadores e especialistas;
- modelo de segurança e confirmação;
- plano de fases;
- estratégia para biblioteca de estilo visual;
- README inicial do projeto.

Ainda faltam o código do servidor MCP, os registros JSON, os testes e os adaptadores reais.

## Próximos passos

1. Implementar o gateway Python e o registro de aplicativos/especialistas.
2. Criar os modos `inspect`, `plan`, `preview` e `execute`.
3. Adicionar auditoria, confirmação e limites de workspace.
4. Criar adaptadores simulados e testes.
5. Implementar o primeiro adaptador real, começando pelo Photoshop ou Blender.
6. Adicionar a biblioteca de estilo visual.
7. Conectar o servidor ao GPT por MCP seguro ou disponibilizar um chat desktop local usando a API da OpenAI.

## Documentação

- [Especificação da arquitetura](docs/superpowers/specs/2026-09-28-creative-control-mcp-design.md)


