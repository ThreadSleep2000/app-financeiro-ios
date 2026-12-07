# Meu Financeiro — iPhone

Aplicativo de finanças pessoais em formato **PWA** (*Progressive Web App*), pensado para uso no iPhone. Permite registrar receitas e despesas e consultar o histórico mensal sem criar conta.

## Funcionalidades

- Créditos e débitos com valor, descrição, categoria e data.
- Lançamentos únicos ou recorrentes mensalmente, com mês final opcional.
- Edição e exclusão de lançamentos. **Atenção:** alterar ou excluir uma recorrência afeta todas as ocorrências, não somente um mês.
- Navegação entre meses anteriores e futuros.
- Painel com resultado mensal, total de receitas, total de despesas, gráfico dos últimos seis meses e gastos por categoria.
- Busca e filtro de lançamentos.
- Exportação e importação de backup em JSON.
- Uso offline depois do primeiro carregamento e da instalação correta do cache.

## Instalação no iPhone

O arquivo HTML aberto diretamente pelo app Arquivos **não equivale à instalação de um PWA**. Publique os arquivos em um endereço HTTPS e então:

1. Abra a URL do aplicativo no **Safari** do iPhone.
2. Toque em **Compartilhar** e escolha **Adicionar à Tela de Início** (em algumas versões do iOS, essa opção aparece em um menu adicional).
3. Confirme a adição e abra o ícone na Tela de Início.
4. Com o aplicativo carregado, teste o funcionamento offline. A primeira visita precisa de internet.

## Publicar com GitHub Pages

1. Crie um repositório no GitHub. Para o fluxo gratuito usual do GitHub Pages, considere que o **site publicado será público**.
2. Envie **o conteúdo da pasta `financas_iphone/` para a raiz do repositório**: `index.html`, `manifest.webmanifest`, `sw.js` e os três ícones. Não envie apenas o ZIP.
3. No repositório, abra **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, selecione `main` e a pasta `/ (root)` e salve.
5. Aguarde a publicação e abra o endereço HTTPS indicado pelo GitHub Pages, geralmente `https://USUARIO.github.io/REPOSITORIO/`.
6. Siga os passos de instalação no Safari.

O código e a interface podem ser vistos por outras pessoas. **Os lançamentos não são enviados ao GitHub Pages:** ficam no armazenamento local do navegador de cada usuário. Isso não impede que alguém com acesso ao aparelho desbloqueado ou aos dados locais os consulte.

## Armazenamento e privacidade

- A versão atual utiliza **`localStorage`**, não IndexedDB.
- Não existe login, sincronização entre dispositivos, servidor de dados nem criptografia dos lançamentos.
- O backup JSON **não é criptografado**: guarde-o em local protegido.
- Apagar dados do Safari, remover dados do site, usar navegação privada ou trocar de aparelho pode causar perda dos registros.
- O armazenamento local não deve ser considerado um backup. Exporte seus dados periodicamente na aba **Dados**.
- O resultado do mês é **receitas menos despesas daquele mês**; não representa necessariamente o saldo acumulado de uma conta bancária.

## Fazer backup e restaurar

**Exportar:** abra a aba **Dados** e toque em **Exportar backup**. Salve o arquivo `.json` no app Arquivos ou em outro local seguro.

**Restaurar:** na aba **Dados**, selecione o arquivo JSON e toque em **Importar backup**. **A importação substitui todos os lançamentos existentes**; exporte o estado atual antes de restaurar.

## Estrutura dos arquivos

```text
financas_iphone/
├── index.html            # Interface, gráficos e lógica financeira
├── manifest.webmanifest  # Configuração de instalação do PWA
├── sw.js                 # Cache para funcionamento offline
├── icon-180.png          # Ícone para dispositivos Apple
├── icon-192.png          # Ícone do PWA
├── icon-512.png          # Ícone do PWA
└── README.md             # Este guia
```

## Limitações conhecidas

- Recorrências não permitem exceções ou alterações em uma ocorrência isolada.
- Não há contas bancárias, cartões, conciliação, marcação de pagamento nem saldo acumulado entre meses.
- Não há sincronização automática entre Safari, aplicativo instalado ou outros aparelhos; mantenha backups.
- O comportamento do armazenamento e do modo offline pode variar conforme a versão do iOS e as políticas de armazenamento do navegador.

## Atualização

Após alterar os arquivos no GitHub, o navegador pode continuar usando uma versão em cache. Para atualizações que mudem o aplicativo, altere também o identificador `CACHE` em `sw.js` (por exemplo, de `financas-iphone-v1` para `financas-iphone-v2`) e publique os arquivos novamente. Faça backup antes de alterações importantes.

## Tecnologias

HTML, CSS, JavaScript, Canvas API, Web App Manifest, Service Worker e `localStorage`. Sem dependências externas.
