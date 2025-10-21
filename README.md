# Linux — Ambiente React Native

Guia para configurar o ambiente de desenvolvimento React Native no **Linux**, com ou sem **Expo**.

---

## 🧩 Passos

### 1. Instalar o JDK 17 (LTS)

Adicione o repositório do JDK e instale a versão 11 (LTS):

```
sudo add-apt-repository ppa:linuxuprising/java
sudo apt-get update
sudo apt-get install openjdk-17-jdk
```

Defina o JDK 17 como padrão:

```
sudo update-alternatives --config java
```

Verifique se está tudo certo:

```
java -version
```

---

### 2. Instalar o Android Studio

Baixe a versão mais recente do Android Studio pelo site oficial:
👉 https://developer.android.com/studio

Crie a pasta onde ficará a SDK Android:

```
mkdir -p ~/Android/Sdk
```

#### Configure as variáveis de ambiente

Abra o arquivo de configuração do shell (.bashrc, .zshrc ou equivalente) e adicione:

```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

Depois, recarregue o shell:

```
source ~/.bashrc
```

#### Extraia e adicione o Android Studio ao PATH

´´´
tar -xvzf android-studio-*.tar.gz
sudo mv android-studio /usr/local/
export PATH=$PATH:/usr/local/android-studio/bin
´´´

Rode o Android Studio:

```
studio.sh
```

Durante a configuração inicial:
- Selecione Standard setup
- Vincule o JDK 11 instalado
- Aponte a pasta SDK para ~/Android/Sdk

---

### 3. Instalar SDKs e criar emulador

No Android Studio:

1. Abra o menu More Actions → SDK Manager
2. Instale:
   - Android SDK Platform
   - Android SDK Tools
   - Android SDK Build-Tools
   - Android Emulator
   - Platform Tools
3. Vá em Virtual Device Manager e crie um emulador Android


### ✅ Pronto!

O ambiente está configurado para desenvolvimento React Native no Linux.
Você pode agora rodar um projeto com:

#### Com Expo:
```
npx create-expo-app MeuApp
cd MeuApp
npx expo start
```

#### Com React Native CLI:
```
npx react-native init MeuApp
cd MeuApp
npx react-native run-android
```
