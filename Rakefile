require "html-proofer"

task default: "test"

task :test do
  sh "bundle exec jekyll build"
  options = {
    assume_extension: ".html",
    allow_hash_href: true,
    # Hints de conexao (rel="preconnect"/"dns-prefetch") apontam para a origem
    # nua, que nao serve nenhum recurso e responde 404. Sao dicas de rede, nao
    # links navegaveis. A folha de estilo em si continua sendo verificada.
    ignore_urls: [
      # Waze retorna 403 ao verificador; destino da ALEC conferido no navegador.
      Regexp.new("\\A" + Regexp.escape('https://ul.waze.com/ul?place=ChIJL2dBZ3GbyJQRQBOxPps2tz0&ll=-22.71400230,-47.35630850&navigate=yes&utm_campaign=default&utm_source=waze_website&utm_medium=lm_share_location'.split('&').first) + "(?:&|\\z)"),
      %r{\Ahttps://fonts\.googleapis\.com/?\z},
      %r{\Ahttps://fonts\.gstatic\.com/?\z},
      # O Instagram responde 429 para os runners do GitHub Actions
      %r{\Ahttps://(www\.)?instagram\.com/},
      # A pagina de erro responde 404 por definicao; o canonical que o
      # jekyll-seo-tag gera para ela aponta para essa mesma URL.
      %r{/404\.html\z}
    ]
  }
  HTMLProofer.check_directory("./_site", options).run
end
