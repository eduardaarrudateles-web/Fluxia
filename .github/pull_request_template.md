<!-- Este pull request vai para a develop. Só o PR de release vai da develop para a main, e o que entra na main vai para o site. -->

## O que muda
<!-- Uma ou duas frases sobre o que quem usa o Fluxia vai notar. -->

## Item do backlog
<!-- Número da issue, por exemplo #12. -->

## Como testar
1. 
2. 

## Antes de pedir revisão
- [ ] Acrescentei a linha em **Não lançado** no `CHANGELOG.md` (Novidades, Melhorias ou Correções).
- [ ] Fiz uma edição manual completa no AS-IS e no TO-BE, sem erro.
- [ ] Testei no navegador comum, como no site, e, se mexi na FLUX, também no claude.ai.
- [ ] Não deixei chave de API, senha nem transcrição real no código.
- [ ] Marquei o revisor do ciclo: Pedro revisa Antonio, Antonio revisa Eduarda, Eduarda revisa Pedro.

## Só no PR de release (develop → main)
- [ ] A seção **Não lançado** virou a versão nova no `CHANGELOG.md`, com a data.
- [ ] Atualizei `APP_VERSION` e `CHANGELOG` no início do script do `fluxia.html`.
- [ ] Depois do merge, abri o site e conferi a versão nova no ar.
