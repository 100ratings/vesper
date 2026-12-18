# StatsCross | GitHub Pages

Frontend estático baseado no HTML fornecido, com fontes Roboto locais e estilos originais.

## Publicação

1. Extraia o ZIP.
2. Envie o conteúdo extraído para a raiz do repositório GitHub, mantendo a pasta assets.
3. Em Settings > Pages, selecione Deploy from a branch, a branch main e / (root).
4. Acesse o endereço de GitHub Pages informado após a publicação.

## Escopo

A interface e os dados incorporados no HTML foram preservados. Os caminhos das fontes foram adaptados para hospedagem na raiz ou em um subdiretório. O idioma continua sendo escolhido pelo aplicativo.

A versão não chama os serviços externos do site original, não coleta localização por IP e não transmite informações de sessão. As rotas de redirecionamento específicas do domínio original foram desativadas para não interferirem no caminho do repositório.

Os recursos dependentes do Firebase, efeitos remotos e peek remoto não funcionam nesta versão estática. Para habilitá-los é necessário um backend próprio e devidamente autorizado. A versão estática usa os dados já incorporados no HTML, não uma API de estatísticas em tempo real.

O arquivo .nojekyll permite servir diretamente os arquivos estáticos.
