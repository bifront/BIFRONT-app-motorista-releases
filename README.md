<div align="center">

<img src="assets/icon.png" alt="Bifront Motorista" width="96">

# Bifront Motorista: versões publicadas

**As versões da app Android do motorista da Bifront Connect.**<br>
Cada Release tem os APKs e os ficheiros que a app lê para saber se há uma versão mais recente.

[![Versão mais recente](https://img.shields.io/github/v/release/bifront/BIFRONT-app-motorista-releases?label=vers%C3%A3o&color=EC631B)](https://github.com/bifront/BIFRONT-app-motorista-releases/releases/latest)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-34A853?logo=android&logoColor=white)](https://developer.android.com/about/versions/nougat)

</div>

## Sobre

A **Bifront Motorista** é a app que o motorista instala no telemóvel: mostra as páginas do motorista da Bifront Connect e envia a posição durante a viagem, com o ecrã desligado. A app não está na Play Store; instala-se a partir das Releases deste repositório.

Este repositório tem só as versões publicadas. O código está num repositório privado, e cada Release daqui é copiada automaticamente quando uma versão nova é publicada.

## Instalar

1. No telemóvel, abre a [versão mais recente](https://github.com/bifront/BIFRONT-app-motorista-releases/releases/latest) e descarrega o ficheiro `bifront-motorista-vX.Y.Z.apk`. O ficheiro terminado em `-dev.apk` é a mesma versão para o ambiente de ensaio da Bifront e só serve com uma conta de teste.
2. Abre o ficheiro descarregado. Se o Android pedir, autoriza o navegador a instalar apps desconhecidas.
3. Abre a app e entra com a conta de motorista.

## Atualizações

Depois de instalada, a app avisa sozinha quando há uma versão nova: ao abrir, lê o JSON da versão mais recente e mostra um aviso com o botão «Atualizar», que descarrega o APK e abre o instalador do Android. O aviso pode fechar-se e não interrompe a viagem em curso.

| Ficheiro                           | O que tem                                                              |
| ---------------------------------- | ---------------------------------------------------------------------- |
| `bifront-motorista-vX.Y.Z.apk`     | A app, assinada com a chave da Bifront                                 |
| `versao.json`                      | A versão (`versao`), o nome do APK (`apk`) e o SHA-256 dele (`sha256`) |
| `bifront-motorista-vX.Y.Z-dev.apk` | A mesma versão, para o ambiente de ensaio                              |
| `versao-dev.json`                  | O mesmo, para o APK de ensaio                                          |

Cada APK lê só o seu JSON e só aceita o seu ficheiro, por isso a app de ensaio nunca se troca pela dos motoristas, nem o contrário. Antes de abrir o instalador, a app confere o SHA-256, o nome do pacote, o certificado, a versão e o canal do APK descarregado. O Android só instala uma versão nova por cima da anterior se estiver assinada com a mesma chave.

## Verificar o APK

Para conferir à mão um APK descarregado, compara o SHA-256 dele com o do JSON correspondente da mesma Release e a impressão digital do certificado com a da Bifront:

```sh
sha256sum bifront-motorista-vX.Y.Z.apk
apksigner verify --print-certs bifront-motorista-vX.Y.Z.apk
```

Impressão digital SHA-256 do certificado: `1130b202ab1a46f59cffaf36bc31026917d09217bad91c385d7ffb653b6a330f`

## Privacidade

A cada abertura, a app pede ao GitHub o seu JSON, o que revela o endereço IP do telemóvel ao GitHub. A app não envia mais nada a este repositório.
