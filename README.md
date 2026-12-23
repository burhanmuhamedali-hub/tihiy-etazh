# tihiy-etazh
Вы уставший на работе уснули и проснулись в 3:13 и пошли в лифт и попали 13 этаж и попали лабиринт с  монстрам
name: Сборка игры
on:
  workflow_dispatch:
  push:
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
      - name: Создать Android-проект
        run: |
          mkdir www
          cp tihiy-etazh.html www/index.html
          npm init -y
          npm install @capacitor/core@8 @capacitor/cli@8 @capacitor/android@8
          npx cap init "Тихий этаж" com.tihiyetazh.game --web-dir www
          npx cap add android
      - name: Собрать APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: tihiy-etazh-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
          
