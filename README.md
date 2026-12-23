# Firmwares ESP32: instalação pelo navegador

Site estático que usa o [ESP Web Tools](https://esphome.github.io/esp-web-tools/) para gravar firmwares no ESP32 direto pelo navegador.

## Publicar no GitHub Pages

1. Crie uma conta em https://github.com (se ainda não tiver).
2. Crie um repositório **público** (ex.: `canaldosnerds`).
3. Envie todos os arquivos desta pasta para o repositório
   (pelo site: "Add file" → "Upload files", arrastando as pastas).
4. No repositório, abra **Settings → Pages**.
   Em "Source" escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
5. Em 1 ou 2 minutos o site fica no ar em https://canaldosnerds.com.br/
   (domínio próprio, configurado no arquivo `CNAME` e em Settings → Pages → Custom domain).

## Adicionar um firmware

1. Crie uma pasta em `firmwares/` (ex.: `firmwares/meu-projeto/`).
2. Copie para ela os `.bin` gerados pelo build (veja abaixo onde ficam).
3. Copie o `manifest.json` de `firmwares/nerd-os-devkit/` e ajuste o nome, a versão, o `chipFamily` e os arquivos.
4. No `index.html`, adicione um bloco na lista `firmwares`.

### Onde ficam os .bin

- **PlatformIO:** `.pio/build/<ambiente>/` contém `bootloader.bin`, `partitions.bin` e `firmware.bin`.
  O `boot_app0.bin` fica em `~/.platformio/packages/framework-arduinoespressif32/tools/partitions/`.
- **Arduino IDE:** Sketch → "Export Compiled Binary". Os arquivos aparecem na pasta `build/` do sketch.
  A IDE também gera um `*.merged.bin`, que já junta tudo.

### Alternativa mais simples: um único .bin

Se você tiver o arquivo "merged" (tudo junto), o manifest fica com uma parte só, no offset 0:

```json
"parts": [{ "path": "firmware.merged.bin", "offset": 0 }]
```

Para gerar com esptool:

```
esptool.py --chip esp32 merge_bin -o firmware.merged.bin \
  0x1000 bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 firmware.bin
```

### Offsets por chip (bootloader)

| Chip | `chipFamily` | Offset do bootloader |
|---|---|---|
| ESP32 | `ESP32` | 0x1000 (4096) |
| ESP32-S2 | `ESP32-S2` | 0x1000 (4096) |
| ESP32-S3 | `ESP32-S3` | 0x0 (0) |
| ESP32-C3 | `ESP32-C3` | 0x0 (0) |

Os outros offsets (partições em 0x8000, boot_app0 em 0xe000, app em 0x10000) são os padrões do Arduino/PlatformIO.

Um mesmo manifest pode ter vários `builds`, um por chip. O site detecta o chip conectado e grava o build certo.

## Vídeos do canal (carrossel)

A lista de vídeos fica em `videos.json` e é atualizada sozinha a cada 6 horas pelo
GitHub Actions (`.github/workflows/videos.yml`), a partir do feed público do canal.
Os Shorts ficam de fora. Para atualizar na hora, abra a aba **Actions** do repositório,
escolha "Atualizar vídeos do canal" e clique em **Run workflow**. Também dá para rodar
no seu computador:

```
python3 scripts/atualizar_videos.py
```

## Posts do Instagram (carrossel)

Os posts exibidos ficam em `instagram.json`, uma lista com os links dos posts ou reels
(ex.: `https://www.instagram.com/p/CODIGO/` ou `https://www.instagram.com/reel/CODIGO/`).
Para trocar, basta editar a lista e fazer commit. A ordem da lista é a ordem do carrossel.
Se a lista ficar vazia, a seção some da página.

## Parceiros do canal

Os parceiros ficam na lista `parceiros`, no fim do `index.html`. Cada bloco tem:

- `categoria`: `"pool"` (Pools de mineração) ou `"app"` (Aplicações);
- `nome`, `tag` (linha curta abaixo do nome), `descricao` e `chips` (destaques);
- `logo`: imagem em `assets/parceiros/` (use `logoCheio: true` se o logo já tiver fundo próprio);
- `url`: link do parceiro;
- `videos`: lista com o `id` (o que vem depois de `v=` no link do YouTube) e o `titulo` de cada vídeo.
  Com mais de um vídeo, o card mostra um carrossel com setas.

## App Android

O APK fica em `app/` e o banner fica na seção `#app` do `index.html`. Para publicar uma versão nova:

1. Copie o novo `.apk` para `app/` e apague o antigo.
2. Na seção `#app`, atualize o link do botão, a versão, o tamanho e o SHA-256 (`shasum -a 256 app/ARQUIVO.apk`).
