<p align="center"><img src="banner.png" alt="SmartPhoto" width="100%"></p>

<p align="center">
  <a href="https://github.com/vicentenetwork-sys/SmartPhoto-releases/releases/latest"><img alt="Última versão" src="https://img.shields.io/github/v/release/vicentenetwork-sys/SmartPhoto-releases?label=vers%C3%A3o&color=185FA5"></a>
  <img alt="Windows 10 e 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0c447c">
  <img alt="Gratuito" src="https://img.shields.io/badge/uso-gratuito-3b6d11">
  <img alt="Fotos no seu PC" src="https://img.shields.io/badge/fotos-no%20seu%20PC-5f5e5a">
</p>

# SmartPhoto

Gestor de fotos que roda no seu PC: importa e **organiza as fotos em pastas automaticamente**, encontra fotos por data, lugar, câmera, tags e pessoas, e **reconhece rostos**, tudo no seu PC e sem internet. Você usa pelo navegador do PC e do celular, em casa ou de fora, com usuário e senha.

## Baixar

1. Baixe o **SmartPhoto-x.y.z-win-x64-portable.zip** da [última versão](https://github.com/vicentenetwork-sys/SmartPhoto-releases/releases/latest).
2. Descompacte a pasta inteira num lugar onde você possa gravar (por exemplo `C:\SmartPhoto`). Não use "Arquivos de Programas".
3. Abra o **SmartPhoto.exe**. O app abre no navegador e fica no ícone ao lado do relógio.

Na primeira vez, escolha a pasta onde a biblioteca vai ficar (de preferência num disco interno, fora do OneDrive).

Passo a passo de todas as funções: **[Manual de uso](MANUAL.md)** (o mesmo texto fica em **Ajuda**, dentro do app).

## O que ele faz

| Função | Como funciona |
|---|---|
| Organização automática | Importa de cartões, celular ou pastas e copia em pastas por regra (padrão Ano / Mês / Dia / Álbum; as tags servem para a busca). Prévia antes, cópia conferida, duplicadas puladas, retomada se o PC desligar. |
| Entrada | O que chega espera separado da biblioteca: você aprova, exclui, põe tags e álbum e resolve as parecidas antes de guardar. |
| Reorganizar | Mude a regra e reorganize a biblioteca com prévia; dá para desfazer. |
| Adotar pastas | Pastas que você já organiza entram na biblioteca onde estão, sem copiar nem mover. |
| Google Fotos | Importa o Google Takeout direto dos zips, com datas, locais, descrições, favoritas e álbuns dos `.json` do Google; a lixeira fica de fora. |
| Busca | Por texto (nome, tag, álbum, cidade, câmera, mês, pessoa) e filtros por período, câmera, lugar e tipo. |
| Escolher as melhores | Revise o que chegou uma foto por vez, pelo teclado ou pelo celular, marque favoritas com o coração e junte rajadas e fotos parecidas, com a mais nítida sugerida. |
| Lugares | Nome da cidade a partir do GPS da foto, sem internet. |
| Editar informações | Corrija data e hora, descrição e local de uma foto ou de várias de uma vez (deslocar as datas mantém a ordem); a foto vai para a pasta do dia certo. |
| Editor de foto | Brilho, contraste, realces, sombras, saturação, temperatura, nitidez, automático, corte, giro e endireitar. Salva uma cópia "(editada).jpg" e guarda a original; dá para voltar. |
| Pessoas | Reconhecimento facial no próprio PC: agrupa rostos, você dá o nome e confirma as sugestões, ou deixa confirmar sozinho acima da semelhança que escolher (e confere depois). Ordem por fotos, por nome ou arrastando, e grupos como Família e Trabalho. |
| Animais | Encontra cães, gatos e outros animais nas fotos, junta os parecidos de cada espécie para você dar um nome e busca por espécie ("cachorro", "gato"), tudo no próprio PC. Com a mesma ordem e os mesmos grupos de Pessoas. |
| iPhone e vídeos | HEIC, HEVC, Live Photos e vídeos com miniatura (pelos codecs do Windows). |
| Outros programas | Tags, álbuns, cidade e pessoas também num arquivo `.xmp` ao lado de cada foto. |
| Segurança | Usuário e senha em todo lugar, autenticador de dois fatores (2FA), desbloqueio com a digital, vários usuários com papéis (administrador, padrão, só ver) e sessões que você encerra de longe. |
| Celular e fora de casa | Acesso seguro (HTTPS) pela rede de casa e, com DDNS, de fora de casa (2FA obrigatório), na porta que você escolher (certificado do SmartPhoto) ou na 443 com Let's Encrypt automático. Instale como app, envie fotos do celular e veja quais já pode apagar dele. |
| Cópias de segurança | Cópia conferida das fotos em outro disco, sozinha ao conectar o HD externo, e cópia diária do banco com **Restaurar**. O que você apaga fica mais 90 dias na cópia. |
| Cópia na nuvem | Opcional: uma cópia criptografada na pasta do seu OneDrive, só com o que mudou, quando você clicar. Depois de enviada, não ocupa o disco. Num PC novo, a biblioteca volta inteira com a chave de recuperação. |
| Compartilhar | Mande várias fotos pelos apps do celular ou baixe um .zip, em JPEG sem o local e sem os dados da câmera, ou no original. |
| Atualização | Avisa quando há versão nova e atualiza com um clique, conferindo a assinatura. |
| Serviço do Windows | Opcional: fica ligado mesmo sem ninguém entrar no PC, para o celular acessar a qualquer hora. |
| Ajuda | Manual de uso dentro do app, com busca e imagens, e um botão "?" em cada tela. |

## Requisitos

- Windows 10 ou 11, 64 bits.
- Para fotos HEIC e vídeos HEVC do iPhone: **Extensões de Imagem HEIF** e **Extensões de Vídeo HEVC** (Microsoft Store). Sem elas as fotos são importadas, mas ficam sem miniatura até você instalar.

## Conferir o download

Cada versão traz o `SHA256SUMS.txt`. No PowerShell:

```powershell
Get-FileHash .\SmartPhoto-x.y.z-win-x64-portable.zip -Algorithm SHA256
```

O resultado deve ser igual à linha do arquivo no `SHA256SUMS.txt`. O Windows pode mostrar o aviso do SmartScreen na primeira vez ("Mais informações" › "Executar assim mesmo"), porque o programa não tem assinatura de código paga.

## Privacidade

As fotos, o banco da biblioteca e os rostos ficam só no seu PC. O SmartPhoto só acessa a internet para verificar se há versão nova (pode ser desligado nas Configurações).

---

© 2026 Reginaldo A. Vicente. Todos os direitos reservados. O SmartPhoto é gratuito para uso pessoal e comercial. Não é permitido modificar, descompilar, redistribuir versões alteradas ou usar o código-fonte sem autorização por escrito do autor. Créditos de terceiros (GeoNames, OpenCV Zoo, ONNX Runtime e outros) na tela Sobre e no arquivo `LICENCAS-TERCEIROS.txt` do pacote.
