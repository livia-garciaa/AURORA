<div align="center">

<a href="https://github.com/livia-garciaa"><img src="https://raw.githubusercontent.com/livia-garciaa/livia-garciaa/main/limen-banner.png" width="560" alt="LIMEN · Lab Criativo"></a>

# ✦ AURORA ✦

Uma experiência visual de legendas de Jão, em que uma noite escura revela uma aurora boreal luminosa.

**LIMEN · Lab Criativo** &nbsp;·&nbsp; Tradução visual &nbsp;·&nbsp; 2026

[**✧ Acessar o projeto**](https://livia-garciaa.github.io/AURORA/) &nbsp;·&nbsp; [**Ver código-fonte**](https://github.com/livia-garciaa/AURORA/tree/main) &nbsp;·&nbsp; [**Baixar ZIP**](https://github.com/livia-garciaa/AURORA/archive/refs/heads/main.zip)

<a href="https://livia-garciaa.github.io/AURORA/docs/apresentacao/demonstracao.mp4"><img src="docs/apresentacao/preview.jpg" width="850" alt="Aurora boreal na cena final"></a>

[▶ Assistir à demonstração (até 10 s · Full HD)](https://livia-garciaa.github.io/AURORA/docs/apresentacao/demonstracao.mp4) · [Arquivo MP4](docs/apresentacao/demonstracao.mp4)

<sub>Captura do projeto em execução · Full HD (1920 × 1080) · Demonstração sem áudio</sub>

</div>

---

## Sobre

Este projeto transforma um trecho de **“Aurora”, de Jão**, em uma experiência visual feita com HTML, CSS e JavaScript. O cenário permanece escuro e atmosférico durante quase todo o trecho. No verso inicial, a palavra “temporal” é acompanhada apenas pela ambientação noturna — sem uma tempestade artificial. A aurora fica discreta no início e ganha intensidade apenas na última frase, quando a letra revela sua imagem central.

A página apresenta apenas as legendas. O arquivo de áudio não é reproduzido nem distribuído pelo repositório.

## Como iniciar

Para iniciar, pressione **Espaço** no teclado, toque/clique em uma área livre da página ou use o botão discreto exibido no centro da experiência. O botão desaparece assim que a sequência começa.

## Sincronização

Os tempos das nove legendas foram mantidos conforme o arquivo SRT enviado para o projeto. A marcação recebida reúne “Entre no meu corpo, seja água, seja fogo” em uma única legenda. As palavras são mantidas na tradução, mas não provocam mudanças para cenas de água ou fogo: a aurora permanece discreta até o verso final. O SRT de referência está em `captions/`.

## ✧ Organização dos arquivos

```text
AURORA/
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   │   ├── aurora-realistic.jpg
│   │   └── capa-tiktok.png
│   ├── js/
│   │   └── script.js
│   └── favicon.svg
├── captions/               # Tempos das legendas
├── docs/apresentacao/       # Imagens e vídeo
├── index.html
├── README.md
├── LICENSE
├── NOTICE.md
├── .gitignore
└── .nojekyll
```

## Tecnologias e execução

HTML, CSS e JavaScript puro. Leia `index.html` para conhecer a interface, `assets/css/style.css` para as animações e `assets/js/script.js` para a sincronização. Abra `index.html` em um navegador ou em um servidor HTTP local.

## Créditos e direitos

“**Aurora**” é uma música de Jão. A composição, a gravação e os direitos sobre a letra original pertencem aos respectivos titulares. Este é um projeto independente, não oficial, sem afiliação com o artista ou sua equipe. O trecho de letra é exibido para fins de apreciação e estudo, com identificação da obra e do intérprete. Nenhum áudio da música é hospedado ou distribuído.

A capa exibida no cartão é a fotografia oficial do álbum *Memórias Póstumas*, de Jão, assinada por Hugo Comte e carregada de um endereço de imagem do Grupo Globo. Ela pertence aos respectivos titulares. O cenário fotográfico de aurora boreal foi criado para esta experiência do LIMEN Archive. Não há uma camada artificial de chuva ou tempestade no primeiro verso. O código e os elementos visuais originais do projeto seguem os termos indicados em [`LICENSE`](LICENSE). Consulte também [`NOTICE.md`](NOTICE.md).

---

<div align="center">

**LIMEN Archive**  
*Feito com cuidado, linha por linha.*

</div>

## Testes

Na raiz do projeto, execute `node --test testes/arquivos.cjs` com Node.js instalado. O teste confere os arquivos locais referenciados pelo HTML, IDs duplicados e a sintaxe dos scripts. A experiência visual e as interações ainda devem ser conferidas no navegador.

Essas verificações são executadas automaticamente pelo [GitHub Actions](https://github.com/livia-garciaa/AURORA/actions/workflows/testes.yml).
