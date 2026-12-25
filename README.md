  - name: Depoyu İndir (Checkout)
    uses: actions/checkout@v4

  - name: Java 17 Kur
    uses: actions/setup-java@v4
    with:
      distribution: 'temurin'
      java-version: '17'

  - name: Node.js 20 Kur
    uses: actions/setup-node@v4
    with:
      node-version: '20'

  - name: Web Dosyasını Hazırla (www/index.html)
    run: |
      mkdir -p www
      if [ -f "horizon_apex.html" ]; then
        cp horizon_apex.html www/index.html
      elif [ -f "index.html" ]; then
        cp index.html www/index.html
      else
        echo "HATA: horizon_apex.html veya index.html bulunamadı!"
        exit 1
      fi

  - name: Capacitor Projesini Oluştur ve Android Ekle
    run: |
      npm init -y
      npm install @capacitor/core @capacitor/cli @capacitor/android
      npx cap init "Horizon Apex" "com.horizonapex.game" --web-dir=www
      npx cap add android
      npx cap sync android

  - name: Android SDK Lisanslarını Onayla ve APK Derle
    run: |
      cd android
      chmod +x gradlew
      ./gradlew assembleDebug --no-daemon

  - name: APK Dosyasını GitHub'a Yükle
    uses: actions/upload-artifact@v4
    with:
      name: Horizon-Apex-APK
      path: android/app/build/outputs/apk/debug/app-debug.apk
