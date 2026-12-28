# MilSocial: Setup de Token Instagram e Sincronização Automática

MilSocial é um módulo opcional de análise de métricas de uma conta profissional do Instagram. Este guia descreve a configuração de um ambiente de demonstração próprio, com uma conta de teste autorizada. Não use credenciais, domínios ou contas de terceiros.

## 1. Converter a Conta do Instagram para Profissional

Consulte a documentação oficial da Meta para os requisitos da conta profissional e as permissões da API. Use uma conta de teste sob seu controle.

## 2. Criar o App na Meta e Gerar Token de Longa Duração

Crie um aplicativo de teste no portal [Meta Developers](https://developers.facebook.com/) e siga as instruções vigentes da plataforma para Instagram Login e acesso a insights. Use somente as permissões necessárias. Trate o token como segredo, sem compartilhá-lo em logs, issues ou arquivos versionados. Revogue-o se houver suspeita de exposição.

## 3. Configurar Variáveis de Ambiente

Consulte [o modelo de configuração](../.env.example) e mantenha os valores reais fora do Git. Os parâmetros de acesso à conta e de sincronização ficam no servidor; uma variável com prefixo `NEXT_PUBLIC_` é pública por definição e nunca deve conter um segredo.

### 3.1 Arquivo `.env.local` (desenvolvimento)

Crie o arquivo local com base no modelo e preencha somente as variáveis do seu ambiente de teste. Gere chaves únicas e fortes; não utilize valores de exemplo fora do desenvolvimento.

### 3.2 Render (API)

Se usar Render ou outro serviço de hospedagem, configure os segredos no gerenciador próprio do ambiente de teste, sem copiá-los para o código.

### 3.3 Vercel (Web)

Se usar Vercel ou outro serviço de hospedagem, configure apenas valores públicos apropriados ao seu ambiente web. Confirme que a API de teste é a de sua propriedade e que a autorização é aplicada no servidor.

## 4. Primeiro Sync Manual e Teste

Acesse o painel da sua instância de teste com uma conta autorizada. Execute uma sincronização manual e compare os dados exibidos com os registros permitidos da conta de teste. O acesso e a atualização dependem das permissões e condições atuais do provedor.

## 5. Automação com GitHub Actions

Automatize apenas depois de verificar o destino, as permissões, a configuração e a execução manual.

### 5.1 Criar o secret com a chave de sincronização

Use o armazenamento de secrets do seu repositório e mantenha os valores restritos ao ambiente correspondente.

### 5.2 O workflow

Revise o workflow de sincronização antes de habilitá-lo. Não execute contra um ambiente que você não controla.

### 5.3 Testar manualmente

Valide com uma execução no ambiente próprio; revise o resultado sem expor informações confidenciais.

## 6. Solução de Problemas

- Se faltar autorização, confira as permissões no portal oficial do provedor e as variáveis no ambiente.
- Se não aparecerem métricas, verifique a conta selecionada, o período e o escopo do token.
- Se o token expirar, siga o procedimento oficial de renovação ou revogação.
- Em caso de falha, consulte logs anonimizados e o estado do serviço. Não compartilhe cabeçalhos de autenticação, chaves ou informações de uma conta real.
- Use o workflow de migrations documentado em [DATABASE.md](DATABASE.md), exclusivamente em uma base de desenvolvimento descartável para testes.

## Referências Rápidas

- [Meta Developers](https://developers.facebook.com/)
- [Modelo de ambiente](../.env.example)
- [Documentação principal](../README.md)
