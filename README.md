و Workflow Build ALPHA Play Store AAB
aab در گیت‌هاب:
keytool -genkey -v -keystore alpha-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias alpha-key
۱.      - name: Build Release AAB
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
          ALPHA_SERVER_URL: ${{ secrets.ALPHA_SERVER_URL }}
        run: ./gradlew bundleRelease
android {
    ...
    buildFeatures {
        buildConfig = true // مطمئن شوید این گزینه فعال است
    }

    defaultConfig {
        ...
        // خواندن آدرس از متغیر محیطی گیت‌هاب و ساخت فیلد در BuildConfig
        def serverUrl = System.getenv("ALPHA_SERVER_URL") ?: "https://default-url.com"
        buildConfigField "String", "ALPHA_SERVER_URL", "\"${serverUrl}\""
    }
}
name: Build Signed Release AAB

on:
  push:
    branches: [ "main" ] # با هر بار پوش روی شاخه main اجرا می‌شود
  workflow_dispatch:      # امکان اجرای دستی از تب Actions

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Decode Keystore
        env:
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
        run: |
          echo "$KEYSTORE_BASE64" | base64 --decode > app/alpha-release.jks

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build Release AAB
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: ./gradlew bundleRelease

      - name: Upload AAB Artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-aab
          path: app/build/outputs/bundle/release/*.aab
android {
    ...
    signingConfigs {
        release {
            storeFile file("alpha-release.jks")
            storePassword System.getenv("KEYSTORE_PASSWORD")
            keyAlias System.getenv("KEY_ALIAS")
            keyPassword System.getenv("KEY_PASSWORD")
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
