# Sawtiyat1

name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Create project
        run: |
          mkdir -p app/src/main/java/com/my/sawtiyat app/src/main/res/drawable app/src/main/assets
          echo 'android.useAndroidX=true' > gradle.properties
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'com.my.sawtiyat'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.my.sawtiyat'
                  minSdk 19
                  targetSdk 35
                  versionCode 1
                  versionName '1.0'
                  multiDexEnabled true
              }
          }
          dependencies {
              implementation 'androidx.multidex:multidex:2.0.1'
              implementation 'androidx.media3:media3-exoplayer:1.4.1'
              implementation 'androidx.media3:media3-exoplayer-hls:1.4.1'
          }
          EOF
          cat > app/src/main/res/drawable/icon.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp" android:height="108dp"
              android:viewportWidth="108" android:viewportHeight="108">
              <path android:fillColor="#000000" android:pathData="M0,0h108v108h-108z"/>
              <path android:fillColor="#4A148C" android:pathData="M54,8a46,46 0 1,0 0.1,0z"/>
              <path android:strokeColor="#FFC94D" android:strokeWidth="5" android:strokeLineCap="round" android:pathData="M36,45a18,18 0 1,1 36,0"/>
              <path android:strokeColor="#FFC94D" android:strokeWidth="4" android:strokeLineCap="round" android:pathData="M27,45a27,27 0 0,1 54,0"/>
              <path android:fillColor="#FFFFFF" android:pathData="M48,45a6,6 0 0,1 12,0v19l14,3q7,2 6,9l-3,16h-25l-16,-19q-2,-7 6,-6l6,5z"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/i_audio.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="24dp" android:height="24dp" android:viewportWidth="24" android:viewportHeight="24">
              <path android:fillColor="#FFFFFF" android:fillType="evenOdd" android:pathData="M12,3v10.6c-0.6,-0.4 -1.3,-0.6 -2,-0.6 -2.2,0 -4,1.8 -4,4s1.8,4 4,4 4,-1.8 4,-4V7h4V3h-6z"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/i_finger.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="56dp" android:height="56dp" android:viewportWidth="24" android:viewportHeight="24">
              <path android:strokeColor="#FFC94D" android:strokeWidth="1.5" android:strokeLineCap="round" android:pathData="M5,9a8,8 0 0,1 14,0"/>
              <path android:strokeColor="#FFC94D" android:strokeWidth="1.5" android:strokeLineCap="round" android:pathData="M4,16c1,-2 1,-3 1,-4a7,7 0 0,1 14,0c0,1 0,2 -0.3,3"/>
              <path android:strokeColor="#FFC94D" android:strokeWidth="1.5" android:strokeLineCap="round" android:pathData="M8,19c1,-2 1.3,-4 1,-7a3,3 0 0,1 6,0c0,3 -0.3,5 -1,7"/>
              <path android:strokeColor="#FFC94D" android:strokeWidth="1.5" android:strokeLineCap="round" android:pathData="M12,12c0,4 -0.7,7 -2,9"/>
              <path android:strokeColor="#FFC94D" android:strokeWidth="1.5" android:strokeLineCap="round" android:pathData="M17,17c-0.2,1 -0.5,2 -1,3"/>
          </vector>
          EOF
          cat > app/src/main/res/drawable/i_exit.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="24dp" android:height="24dp" android:viewportWidth="24" android:viewportHeight="24">
              <path android:fillColor="#FFFFFF" android:fillType="evenOdd" android:pathData="M10.1,15.6L11.5,17l5,-5 -5,-5 -1.4,1.4 2.6,2.6H3v2h9.7zM19,3H5c-1.1,0 -2,0.9 -2,2v4h2V5h14v14H5v-4H3v4c0,1.1 0.9,2 2,2h14c1.1,0 2,-0.9 2,-2V5c0,-1.1 -0.9,-2 -2,-2z"/>
          </vector>
          EOF
          cat > app/src/main/assets/anis.m3u <<'EOF'
          #EXTM3U
          #EXTINF:-1,Anis Max 1
          http://radio.anisfm.vip/live/mx/1
          #EXTINF:-1,Anis Max 2
          http://radio.anisfm.vip/live/mx/2
          #EXTINF:-1,Anis Max 3
          http://radio.anisfm.vip/live/mx/3
          #EXTINF:-1,Anis Max 4
          http://radio.anisfm.vip/live/mx/4
          #EXTINF:-1,Anis Max 5
          http://radio.anisfm.vip/live/mx/5
          #EXTINF:-1,Anis Max 6
          http://radio.anisfm.vip/live/mx/6
          #EXTINF:-1,Anis Sport 1
          http://radio.anisfm.vip/live/pn/1
          #EXTINF:-1,Anis Sport 2
          http://radio.anisfm.vip/live/pn/2
          #EXTINF:-1,Anis Sport 3
          http://radio.anisfm.vip/live/pn/3
          #EXTINF:-1,Anis Sport 4
          http://radio.anisfm.vip/live/pn/4
          #EXTINF:-1,Anis Sport 5
          http://radio.anisfm.vip/live/pn/5
          #EXTINF:-1,Anis Sport 6
          http://radio.anisfm.vip/live/pn/6
          #EXTINF:-1,Anis Sport 7
          http://radio.anisfm.vip/live/pn/7
          #EXTINF:-1,Anis Sport 8
          http://radio.anisfm.vip/live/pn/8
          #EXTINF:-1,Anis Sport 9
          http://radio.anisfm.vip/live/pn/9
          #EXTINF:-1,Anis Italy 1
          http://radio.anisfm.vip/live/it/1
          #EXTINF:-1,Anis Italy 2
          http://radio.anisfm.vip/live/it/2
          #EXTINF:-1,Anis DE 1
          http://radio.anisfm.vip/live/gr/1
          #EXTINF:-1,Anis DE 2
          http://radio.anisfm.vip/live/gr/2
          #EXTINF:-1,Anis Thm8h 1
          http://radio.anisfm.vip/live/sa/1
          #EXTINF:-1,Anis Thm8h 2
          http://radio.anisfm.vip/live/sa/2
          #EXTINF:-1,Anis Thm8h 3
          http://radio.anisfm.vip/live/sa/3
          #EXTINF:-1,Anis Shasha
          http://radio.anisfm.vip/live/sha/1
          #EXTINF:-1,Anis Shahid
          http://radio.anisfm.vip/live/sha/2
          #EXTINF:-1,Anis EN 1
          http://radio.anisfm.vip/live/pn/1EN
          #EXTINF:-1,Anis EN 2
          http://radio.anisfm.vip/live/pn/2EN
          #EXTINF:-1,Anis FR 1
          http://radio.anisfm.vip/live/pn/1FR
          #EXTINF:-1,Anis FR 2
          http://radio.anisfm.vip/live/pn/2FR
          #EXTINF:-1,Anis Xtra 1
          http://radio.anisfm.vip/live/sha/XR1
          #EXTINF:-1,Anis Xtra 2
          http://radio.anisfm.vip/live/sha/XR2
          #EXTINF:-1,Anis Al Kass 1
          http://radio.anisfm.vip/live/sha/K1
          #EXTINF:-1,Anis Al Kass 2
          http://radio.anisfm.vip/live/sha/K2
          #EXTINF:-1,Anis Max 1 Low
          http://radio.anisfm.vip/live/mx/1L
          #EXTINF:-1,Anis Max 2 Low
          http://radio.anisfm.vip/live/mx/2L
          #EXTINF:-1,Anis Max 3 Low
          http://radio.anisfm.vip/live/mx/3L
          #EXTINF:-1,Anis Max 4 Low
          http://radio.anisfm.vip/live/mx/4L
          #EXTINF:-1,Anis Max 5 Low
          http://radio.anisfm.vip/live/mx/5L
          #EXTINF:-1,Anis Max 6 Low
          http://radio.anisfm.vip/live/mx/6L
          #EXTINF:-1,Anis FM News
          https://s2.anisfm.pp.ua/B-News
          #EXTINF:-1,Anis S2 - Sport 1
          https://s2.anisfm.vip/B1
          #EXTINF:-1,Anis S2 - Sport 2
          https://s2.anisfm.vip/B2
          #EXTINF:-1,Anis S2 - Sport 3
          https://s2.anisfm.vip/B3
          #EXTINF:-1,Anis S2 - Sport 4
          https://s2.anisfm.vip/B4
          #EXTINF:-1,Anis S2 - Sport 5
          https://s2.anisfm.vip/B5
          #EXTINF:-1,Anis S2 - Sport 6
          https://s2.anisfm.vip/B6
          #EXTINF:-1,Anis S2 - Sport 7
          https://s2.anisfm.vip/B7
          #EXTINF:-1,Anis S2 - Sport 8
          https://s2.anisfm.vip/B8
          #EXTINF:-1,Anis S2 - Sport 9
          https://s2.anisfm.vip/B9
          #EXTINF:-1,Anis S2 - Xtra 1
          https://s2.anisfm.vip/BX1
          #EXTINF:-1,Anis S2 - Xtra 2
          https://s2.anisfm.vip/BX2
          #EXTINF:-1,Anis S2 - Xtra 3
          https://s2.anisfm.vip/BX3
          #EXTINF:-1,Anis S2 - Xtra 4
          https://s2.anisfm.vip/BX4
          #EXTINF:-1,Anis S2 - Xtra 5
          https://s2.anisfm.vip/BX5
          #EXTINF:-1,Anis S2 - Xtra 6
          https://s2.anisfm.vip/BX6
          EOF
          cat > app/src/main/assets/fox.m3u <<'EOF'
          #EXTM3U
          #EXTINF:-1,FoX FM Live 1
          http://vulpfm.cc/live1
          #EXTINF:-1,FoX FM Live 2
          http://vulpfm.cc/live2
          #EXTINF:-1,FoX FM Live 3
          http://vulpfm.cc/live3
          #EXTINF:-1,FoX FM Live 4
          http://vulpfm.cc/live4
          #EXTINF:-1,FoX FM 1
          http://vulpfm.cc/1
          #EXTINF:-1,FoX FM 2
          http://vulpfm.cc/2
          #EXTINF:-1,FoX FM 3
          http://vulpfm.cc/3
          #EXTINF:-1,FoX FM 4
          http://vulpfm.cc/4
          #EXTINF:-1,FoX FM 5
          http://vulpfm.cc/5
          #EXTINF:-1,FoX FM 6
          http://vulpfm.cc/6
          #EXTINF:-1,FoX FM 7
          http://vulpfm.cc/7
          #EXTINF:-1,FoX FM 8
          http://vulpfm.cc/8
          #EXTINF:-1,FoX FM 9
          http://vulpfm.cc/9
          #EXTINF:-1,FoX FM StarzPlay 1
          http://vulpfm.cc/starzplay1
          #EXTINF:-1,FoX FM StarzPlay 2
          http://vulpfm.cc/starzplay2
          #EXTINF:-1,FoX FM Shasha 1
          http://vulpfm.cc/shasha1
          #EXTINF:-1,FoX FM Shasha 2
          http://vulpfm.cc/shasha2
          #EXTINF:-1,FoX FM Thmanyah 1
          http://vulpfm.cc/thmanyah1
          #EXTINF:-1,FoX FM Thmanyah 2
          http://vulpfm.cc/thmanyah2
          #EXTINF:-1,FoX FM Thmanyah 3
          http://vulpfm.cc/thmanyah3
          #EXTINF:-1,FoX FM Shahid 1
          http://vulpfm.cc/shahid1
          #EXTINF:-1,FoX FM Shahid 2
          http://vulpfm.cc/shahid2
          #EXTINF:-1,FoX FM Alkass 5
          http://vulpfm.cc/alkass5
          #EXTINF:-1,FoX FM Alkass 6
          http://vulpfm.cc/alkass6
          #EXTINF:-1,FoX FM Alkass 7
          http://vulpfm.cc/alkass7
          #EXTINF:-1,FoX FM Alkass 8
          http://vulpfm.cc/alkass8
          #EXTINF:-1,FoX FM Xtra 1
          http://vulpfm.cc/xtra1
          #EXTINF:-1,FoX FM Xtra 2
          http://vulpfm.cc/xtra2
          #EXTINF:-1,FoX FM Xtra 3
          http://vulpfm.cc/xtra3
          #EXTINF:-1,FoX FM EN 1
          http://vulpfm.cc/en1
          #EXTINF:-1,FoX FM EN 2
          http://vulpfm.cc/en2
          #EXTINF:-1,FoX FM FR 1
          http://vulpfm.cc/fr1
          #EXTINF:-1,FoX FM FR 2
          http://vulpfm.cc/fr2
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET"/>
              <uses-permission android:name="android.permission.RECORD_AUDIO"/>
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK"/>
              <uses-permission android:name="android.permission.WAKE_LOCK"/>
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
              <uses-feature android:name="android.hardware.microphone" android:required="false"/>
              <uses-feature android:name="android.hardware.touchscreen" android:required="false"/>
              <application android:name="androidx.multidex.MultiDexApplication"
                  android:label="صوتيات" android:icon="@drawable/icon" android:usesCleartextTraffic="true"
                  android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true" android:launchMode="singleTask"
                      android:configChanges="orientation|screenSize|keyboardHidden">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
                  <service android:name=".PlayService" android:exported="false"
                      android:foregroundServiceType="mediaPlayback"/>
              </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/my/sawtiyat/MainActivity.java <<'EOF'
          package com.my.sawtiyat;

          import android.app.*;
          import android.content.Intent;
          import android.database.Cursor;
          import android.graphics.Color;
          import android.graphics.drawable.*;
          import android.net.Uri;
          import android.os.Bundle;
          import android.provider.OpenableColumns;
          import android.view.*;
          import android.widget.*;
          import java.io.*;
          import java.net.URL;
          import java.net.URLConnection;
          import java.util.*;

          public class MainActivity extends Activity {
              private static final String TYPES = ".*\\.(m3u|m3u8|mp3|m4a|aac|wav|ogg|flac|opus|amr)";
              private AudioPlayer audio;
              private LinearLayout box;

              @Override
              protected void onCreate(Bundle state) {
                  super.onCreate(state);
                  audio = new AudioPlayer(this);
                  ScrollView scroll = new ScrollView(this);
                  scroll.setBackgroundColor(0xFF141821);
                  box = new LinearLayout(this);
                  box.setOrientation(LinearLayout.VERTICAL);
                  box.setPadding(dp(16), dp(16), dp(16), dp(16));
                  scroll.addView(box);
                  setContentView(scroll);
                  refresh();
              }

              @Override
              protected void onStart() {
                  super.onStart();
                  audio.front(true);
              }

              @Override
              protected void onStop() {
                  audio.front(false);
                  super.onStop();
              }

              @Override
              protected void onDestroy() {
                  audio.detach();
                  super.onDestroy();
              }

              private int dp(int v) {
                  return Math.round(v * getResources().getDisplayMetrics().density);
              }

              private void toast(String text) {
                  Toast.makeText(this, text, Toast.LENGTH_LONG).show();
              }

              private File folder() {
                  File f = new File(getFilesDir(), "files");
                  f.mkdirs();
                  return f;
              }

              private Drawable shape(int color) {
                  GradientDrawable g = new GradientDrawable();
                  g.setColor(color);
                  g.setCornerRadius(dp(24));
                  return g;
              }

              // The focused colour lets a remote control show where it is.
              private Button add(String text, Runnable run) {
                  Button b = new Button(this);
                  b.setText(text);
                  b.setAllCaps(false);
                  b.setTextSize(17);
                  b.setTextColor(Color.WHITE);
                  StateListDrawable look = new StateListDrawable();
                  look.addState(new int[]{android.R.attr.state_focused}, shape(0xFF3D6FD9));
                  look.addState(new int[]{android.R.attr.state_pressed}, shape(0xFF3D6FD9));
                  look.addState(new int[]{}, shape(0xFF262B36));
                  b.setBackground(look);
                  b.setOnClickListener(v -> run.run());
                  LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(-1, dp(58));
                  lp.setMargins(0, dp(5), 0, dp(5));
                  box.addView(b, lp);
                  return b;
              }

              private void refresh() {
                  box.removeAllViews();
                  add("🎧 أنيس FM", () -> bundled("anis.m3u", "أنيس FM")).requestFocus();
                  add("🎧 فوكس FM", () -> bundled("fox.m3u", "فوكس FM"));
                  add("➕ إضافة من الملفات", this::pick);
                  add("🔗 إضافة من رابط", this::askLink);
                  File[] files = folder().listFiles();
                  if (files == null) return;
                  for (File f : files)
                      add(f.getName(), () -> open(f)).setOnLongClickListener(v -> {
                          new AlertDialog.Builder(this).setTitle("حذف " + f.getName() + "؟")
                                  .setPositiveButton("حذف", (d, w) -> {
                                      f.delete();
                                      refresh();
                                  }).setNegativeButton("إلغاء", null).show();
                          return true;
                      });
              }

              private void bundled(String asset, String title) {
                  try {
                      audio.list(title, AudioPlayer.parse(getAssets().open(asset)));
                  } catch (IOException e) {
                      toast("ما كدرت أقرأ القائمة");
                  }
              }

              private void open(File f) {
                  try {
                      if (f.getName().toLowerCase(Locale.US).matches(".*\\.m3u8?")) {
                          List<AudioPlayer.Item> items = AudioPlayer.parse(f);
                          if (items.isEmpty()) toast("القائمة فارغة");
                          else audio.list(f.getName(), items);
                          return;
                      }
                      AudioPlayer.Item one = new AudioPlayer.Item();
                      one.name = f.getName();
                      one.url = Uri.fromFile(f).toString();
                      audio.play(one);
                  } catch (IOException e) {
                      toast("ما كدرت أقرأ الملف");
                  }
              }

              private void pick() {
                  Intent i = new Intent(Intent.ACTION_OPEN_DOCUMENT);
                  i.addCategory(Intent.CATEGORY_OPENABLE);
                  i.setType("*/*");
                  try {
                      startActivityForResult(i, 2);
                  } catch (Exception first) {
                      try {
                          startActivityForResult(i.setAction(Intent.ACTION_GET_CONTENT), 2);
                      } catch (Exception e) {
                          toast("هالشاشة ما بيها مدير ملفات");
                      }
                  }
              }

              @Override
              protected void onActivityResult(int code, int result, Intent data) {
                  if (code != 2 || result != RESULT_OK || data == null || data.getData() == null) return;
                  Uri uri = data.getData();
                  String name = uri.getLastPathSegment();
                  try (Cursor c = getContentResolver().query(uri, null, null, null, null)) {
                      if (c != null && c.moveToFirst()) {
                          int at = c.getColumnIndex(OpenableColumns.DISPLAY_NAME);
                          if (at >= 0) name = c.getString(at);
                      }
                  }
                  if (name == null || !name.toLowerCase(Locale.US).matches(TYPES)) {
                      toast("اختار ملف صوتي أو m3u");
                      return;
                  }
                  try (InputStream in = getContentResolver().openInputStream(uri)) {
                      copy(in, new File(folder(), new File(name).getName()));
                  } catch (IOException e) {
                      toast("ما كدرت أضيف الملف");
                  }
                  refresh();
              }

              private static void copy(InputStream in, File to) throws IOException {
                  try (OutputStream out = new FileOutputStream(to)) {
                      byte[] buf = new byte[8192];
                      for (int n; (n = in.read(buf)) > 0; ) out.write(buf, 0, n);
                  }
              }

              private EditText field(LinearLayout into, String hint) {
                  EditText e = new EditText(this);
                  e.setHint(hint);
                  e.setSingleLine(true);
                  into.addView(e);
                  return e;
              }

              private void askLink() {
                  LinearLayout form = new LinearLayout(this);
                  form.setOrientation(LinearLayout.VERTICAL);
                  form.setPadding(dp(20), dp(8), dp(20), 0);
                  EditText name = field(form, "الاسم");
                  EditText link = field(form, "الرابط http://");
                  new AlertDialog.Builder(this).setTitle("إضافة من رابط").setView(form)
                          .setPositiveButton("إضافة", (d, w) -> save(name.getText().toString(), link.getText().toString().trim()))
                          .setNegativeButton("إلغاء", null).show();
              }

              private void save(String name, String link) {
                  if (!link.contains("://")) {
                      toast("الرابط غير صحيح");
                      return;
                  }
                  String clean = name.replaceAll("[\\\\/:*?\"<>|,\r\n]", " ").trim();
                  if (clean.isEmpty()) clean = "صوتية " + System.currentTimeMillis() % 10000;
                  File target = new File(folder(), clean + ".m3u");
                  // a link to a list is downloaded, a link to one stream is saved as it is
                  if (link.toLowerCase(Locale.US).split("\\?")[0].endsWith(".m3u")) {
                      new Thread(() -> {
                          try {
                              URLConnection u = new URL(link).openConnection();
                              u.setConnectTimeout(8000);
                              u.setReadTimeout(8000);
                              try (InputStream in = u.getInputStream()) {
                                  copy(in, target);
                              }
                              runOnUiThread(this::refresh);
                          } catch (IOException e) {
                              runOnUiThread(() -> toast("ما كدرت أنزّل القائمة"));
                          }
                      }).start();
                      return;
                  }
                  String text = "#EXTM3U\n#EXTINF:-1," + clean + "\n" + link + "\n";
                  try {
                      copy(new ByteArrayInputStream(text.getBytes("UTF-8")), target);
                  } catch (IOException e) {
                      toast("ما كدرت أحفظ الرابط");
                  }
                  refresh();
              }
          }
          EOF
          cat > app/src/main/java/com/my/sawtiyat/AudioPlayer.java <<'EOF'
          package com.my.sawtiyat;

          import android.app.*;
          import android.content.Context;
          import android.content.Intent;
          import android.net.Uri;
          import android.provider.Settings;
          import android.graphics.*;
          import android.graphics.drawable.GradientDrawable;
          import android.media.*;
          import android.view.*;
          import android.widget.*;
          import androidx.media3.common.*;
          import androidx.media3.common.audio.AudioProcessor;
          import androidx.media3.common.audio.BaseAudioProcessor;
          import androidx.media3.datasource.*;
          import androidx.media3.exoplayer.*;
          import androidx.media3.exoplayer.audio.AudioSink;
          import androidx.media3.exoplayer.audio.DefaultAudioSink;
          import androidx.media3.exoplayer.source.DefaultMediaSourceFactory;
          import java.io.*;
          import java.net.*;
          import java.nio.*;
          import java.util.*;
          import java.util.concurrent.*;

          final class AudioPlayer {
              static final class Item {
                  String name = "", url = "", logo = "", agent = "Sawtiyat";
              }

              private static final int RATE = 16000, MAX_DELAY = 120, FRAMES = 3000, LISTEN = 400;
              private final Activity app;
              private final ExecutorService pool = Executors.newFixedThreadPool(3);
              private final Map<String, Bitmap> logos = new ConcurrentHashMap<>();
              private static ExoPlayer player;
              private static Delay delay;
              private static volatile boolean listening;
              private static Item playing;
              private static String status = "";
              private static TextView stateView;
              private static AlertDialog open;
              private static View bubble;
              private static Context ctx;
              private static AudioPlayer ui;
              private static boolean front, openOnStart;

              AudioPlayer(Activity a) {
                  app = a;
                  ctx = a.getApplicationContext();
                  ui = this;
              }

              static List<Item> parse(File f) throws IOException {
                  return parse(new FileInputStream(f));
              }

              static List<Item> parse(InputStream stream) throws IOException {
                  List<Item> out = new ArrayList<>();
                  try (BufferedReader in = new BufferedReader(new InputStreamReader(stream, "UTF-8"))) {
                      Item it = new Item();
                      String line;
                      while ((line = in.readLine()) != null) {
                          line = line.replace("\uFEFF", "").trim();
                          if (line.startsWith("#EXTINF")) {
                              it.name = line.substring(line.lastIndexOf(',') + 1).trim();
                              int a = line.indexOf("tvg-logo=\"");
                              if (a >= 0) {
                                  int b = line.indexOf('"', a + 10);
                                  if (b > 0) it.logo = line.substring(a + 10, b);
                              }
                          } else if (line.startsWith("#EXTVLCOPT:http-user-agent=")) {
                              it.agent = line.substring(line.indexOf('=') + 1);
                          } else if (!line.startsWith("#") && line.contains("://")) {
                              int bar = line.indexOf('|');
                              it.url = bar < 0 ? line : line.substring(0, bar);
                              int ua = line.indexOf("User-Agent=");
                              if (bar > 0 && ua > bar) it.agent = line.substring(ua + 11).split("&")[0];
                              if (it.name.isEmpty()) it.name = it.url;
                              out.add(it);
                              it = new Item();
                          }
                      }
                  }
                  return out;
              }

              private int dp(int v) {
                  return Math.round(v * app.getResources().getDisplayMetrics().density);
              }

              private void logo(ImageView view, Item it) {
                  String id = it.logo.isEmpty() ? it.name : it.logo;
                  view.setTag(it.logo);
                  Bitmap cached = logos.get(id);
                  if (cached != null) {
                      view.setImageBitmap(cached);
                      return;
                  }
                  Bitmap b = Bitmap.createBitmap(dp(96), dp(96), Bitmap.Config.ARGB_8888);
                  Canvas c = new Canvas(b);
                  Paint p = new Paint(Paint.ANTI_ALIAS_FLAG);
                  String low = it.name.toLowerCase(Locale.US);
                  boolean anis = low.startsWith("anis"), fox = low.startsWith("fox");
                  String tag = anis ? it.name.substring(4).trim() : fox ? it.name.replaceFirst("(?i)^fox( fm)?", "").trim() : "";
                  float hue = anis ? 215 : fox ? 22 : Math.abs(it.name.hashCode() % 360), mid = dp(48);
                  p.setShader(new LinearGradient(0, 0, dp(96), dp(96), Color.HSVToColor(new float[]{hue, 0.65f, 0.85f}),
                          Color.HSVToColor(new float[]{(hue + 40) % 360, 0.8f, 0.45f}), Shader.TileMode.CLAMP));
                  c.drawCircle(mid, mid, mid, p);
                  p.setShader(null);
                  p.setColor(Color.WHITE);
                  p.setStyle(Paint.Style.STROKE);
                  p.setStrokeWidth(dp(5));
                  c.drawArc(new RectF(dp(20), dp(18), dp(76), dp(74)), 180, 180, false, p);
                  p.setStyle(Paint.Style.FILL);
                  c.drawRoundRect(new RectF(dp(15), dp(44), dp(27), dp(66)), dp(5), dp(5), p);
                  c.drawRoundRect(new RectF(dp(69), dp(44), dp(81), dp(66)), dp(5), dp(5), p);
                  p.setTextSize(dp(30));
                  p.setTextAlign(Paint.Align.CENTER);
                  p.setTypeface(Typeface.DEFAULT_BOLD);
                  if (anis || fox) {
                      p.setColor(anis ? 0xFFFFC94D : Color.WHITE);
                      p.setTextSize(dp(18));
                      c.drawText(anis ? "ANIS" : "FOX", mid, dp(52), p);
                      p.setColor(Color.WHITE);
                      p.setTextSize(dp(11));
                      while (p.measureText(tag) > dp(62) && p.getTextSize() > dp(7)) p.setTextSize(p.getTextSize() - 1);
                      c.drawText(tag.toUpperCase(Locale.US), mid, dp(80), p);
                  } else c.drawText(it.name.isEmpty() ? "?" : it.name.substring(0, it.name.offsetByCodePoints(0, 1)), mid, dp(68), p);
                  view.setImageBitmap(b);
                  if (it.logo.isEmpty()) logos.put(it.name, b);
                  if (!it.logo.startsWith("http")) return;
                  pool.execute(() -> {
                      try {
                          URLConnection u = new URL(it.logo).openConnection();
                          u.setConnectTimeout(5000);
                          u.setReadTimeout(5000);
                          try (InputStream in = u.getInputStream()) {
                              Bitmap got = BitmapFactory.decodeStream(in);
                              if (got == null) return;
                              logos.put(it.logo, got);
                              app.runOnUiThread(() -> {
                                  if (it.logo.equals(view.getTag())) view.setImageBitmap(got);
                              });
                          }
                      } catch (Exception ignored) { }
                  });
              }

              void list(String title, List<Item> items) {
                  ArrayAdapter<Item> adapter = new ArrayAdapter<Item>(app, 0, items) {
                      @Override
                      public View getView(int i, View old, ViewGroup parent) {
                          LinearLayout r = new LinearLayout(app);
                          r.setGravity(Gravity.CENTER_VERTICAL);
                          r.setPadding(dp(16), dp(8), dp(16), dp(8));
                          ImageView img = new ImageView(app);
                          r.addView(img, dp(48), dp(48));
                          logo(img, getItem(i));
                          TextView t = new TextView(app);
                          t.setText(getItem(i).name);
                          t.setTextSize(16);
                          t.setPadding(dp(12), 0, dp(12), 0);
                          r.addView(t);
                          return r;
                      }
                  };
                  new AlertDialog.Builder(app).setTitle(title).setAdapter(adapter, (d, i) -> play(items.get(i))).show();
              }

              private GradientDrawable round(int color, int radius) {
                  GradientDrawable g = new GradientDrawable();
                  g.setColor(color);
                  g.setCornerRadius(dp(radius));
                  return g;
              }

              private Button button(LinearLayout row, String text, Runnable run) {
                  Button b = new Button(app);
                  b.setText(text);
                  b.setAllCaps(false);
                  b.setTextColor(Color.WHITE);
                  android.graphics.drawable.StateListDrawable look = new android.graphics.drawable.StateListDrawable();
                  look.addState(new int[]{android.R.attr.state_focused}, round(0xFF3D6FD9, 24));
                  look.addState(new int[]{android.R.attr.state_pressed}, round(0xFF3D6FD9, 24));
                  look.addState(new int[]{}, round(0xFF262B36, 24));
                  b.setBackground(look);
                  if (android.os.Build.VERSION.SDK_INT >= 21) b.setStateListAnimator(null);
                  b.setOnClickListener(v -> run.run());
                  LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(0, dp(46), 1);
                  lp.setMargins(dp(4), dp(4), dp(4), dp(4));
                  row.addView(b, lp);
                  return b;
              }

              private LinearLayout row(LinearLayout box) {
                  LinearLayout r = new LinearLayout(app);
                  r.setLayoutDirection(View.LAYOUT_DIRECTION_LTR);
                  box.addView(r);
                  return r;
              }

              void play(Item it) {
                  if (android.os.Build.VERSION.SDK_INT >= 33
                          && app.checkSelfPermission("android.permission.POST_NOTIFICATIONS") != 0)
                      app.requestPermissions(new String[]{"android.permission.POST_NOTIFICATIONS"}, 4);
                  if (player == null || playing == null || !playing.url.equals(it.url)) start(ctx, it);
                  show();
              }

              private static void start(Context app, final Item it) {
                  release();
                  playing = it;
                  status = "جاري الاتصال...";
                  final Delay d0 = new Delay();
                  delay = d0;
                  DefaultRenderersFactory renderers = new DefaultRenderersFactory(app) {
                      @Override
                      protected AudioSink buildAudioSink(Context context, boolean floatOut, boolean params) {
                          return new DefaultAudioSink.Builder(context).setAudioProcessors(new AudioProcessor[]{d0}).build();
                      }
                  };
                  DefaultHttpDataSource.Factory http = new DefaultHttpDataSource.Factory()
                          .setUserAgent(it.agent).setAllowCrossProtocolRedirects(true);
                  player = new ExoPlayer.Builder(app, renderers)
                          .setMediaSourceFactory(new DefaultMediaSourceFactory(new DefaultDataSource.Factory(app, http)))
                          .setWakeMode(C.WAKE_MODE_NETWORK)
                          .build();

                  final ExoPlayer current = player;
                  final boolean[] retried = {false}, started = {false}, waiting = {false};
                  final android.os.Handler timer = new android.os.Handler(android.os.Looper.getMainLooper());
                  // A new connection starts at the live point, not where the sound stopped.
                  final Runnable reconnect = new Runnable() {
                      @Override
                      public void run() {
                          if (player != current || !waiting[0]) return;
                          MediaItem.Builder item = new MediaItem.Builder().setUri(it.url);
                          if (retried[0]) item.setMimeType(MimeTypes.APPLICATION_M3U8);
                          current.stop();
                          current.setMediaItem(item.build(), true);
                          current.prepare();
                          current.play();
                          timer.postDelayed(this, 8000);
                      }
                  };
                  final Runnable lost = () -> {
                      say("النت ضعيف، جاري إعادة الاتصال...");
                      if (!waiting[0]) {
                          waiting[0] = true;
                          timer.postDelayed(reconnect, 2000);
                      }
                  };
                  current.addListener(new Player.Listener() {
                      @Override
                      public void onPlaybackStateChanged(int s) {
                          if (s == Player.STATE_READY) {
                              started[0] = true;
                              waiting[0] = false;
                              timer.removeCallbacks(reconnect);
                              say(label());
                          } else if (started[0] && (s == Player.STATE_BUFFERING || s == Player.STATE_ENDED)) {
                              lost.run();
                          } else if (s == Player.STATE_BUFFERING) {
                              say("جاري التحميل...");
                          } else if (s == Player.STATE_ENDED) {
                              say("انتهى البث");
                          }
                      }

                      @Override
                      public void onPlayerError(PlaybackException e) {
                          if (started[0]) {
                              lost.run();
                          } else if (!retried[0]) {
                              retried[0] = true;
                              current.setMediaItem(new MediaItem.Builder().setUri(it.url)
                                      .setMimeType(MimeTypes.APPLICATION_M3U8).build());
                              current.prepare();
                          } else say("ما اشتغل الرابط: " + e.getErrorCodeName());
                      }
                  });

                  current.setMediaItem(MediaItem.fromUri(it.url));
                  current.prepare();
                  current.play();
                  Intent service = new Intent(app, PlayService.class).putExtra("name", it.name);
                  if (android.os.Build.VERSION.SDK_INT >= 26) app.startForegroundService(service);
                  else app.startService(service);
                }

                private void show() {
                  if (open != null || player == null) return;
                  final Delay d0 = delay;
                  LinearLayout box = new LinearLayout(app);
                  box.setOrientation(LinearLayout.VERTICAL);
                  box.setPadding(dp(12), dp(12), dp(12), dp(8));
                  box.setKeepScreenOn(true);
                  box.setBackground(round(0xFF141821, 24));
                  TextView name = new TextView(app);
                  name.setText(playing.name);
                  name.setTextSize(20);
                  name.setTextColor(Color.WHITE);
                  name.setGravity(Gravity.CENTER);
                  name.setPadding(0, dp(4), 0, dp(10));
                  box.addView(name);
                  ImageView img = new ImageView(app);
                  box.addView(img, -1, dp(96));
                  logo(img, playing);
                  TextView state = new TextView(app);
                  state.setGravity(Gravity.CENTER);
                  state.setTextColor(0xFFFFC94D);
                  state.setPadding(0, dp(8), 0, dp(8));
                  state.setText(status);
                  stateView = state;
                  box.addView(state);

                  // The last 15 seconds of real sound; a red line means nothing arrived.
                  box.addView(new Scope(app, d0), -1, dp(110));

                  LinearLayout a = row(box);
                  button(a, "-10 ث", () -> { d0.shift(10); state.setText(label()); });
                  Button pause = button(a, d0.paused ? "تشغيل" : "إيقاف مؤقت", () -> { });
                  pause.setOnClickListener(v -> {
                      d0.paused = !d0.paused;
                      pause.setText(d0.paused ? "تشغيل" : "إيقاف مؤقت");
                      state.setText(label());
                  });
                  button(a, "+10 ث", () -> { d0.shift(-10); state.setText(label()); });
                  LinearLayout b = row(box);
                  button(b, "أخّر 0.5", () -> { d0.shift(0.5); state.setText(label()); });
                  button(b, "مباشر", () -> { d0.set(0); state.setText(label()); });
                  button(b, "قدّم 0.5", () -> { d0.shift(-0.5); state.setText(label()); });
                  FrameLayout slot = new FrameLayout(app);
                  ImageView finger = new ImageView(app);
                  finger.setImageResource(R.drawable.i_finger);
                  finger.setPadding(dp(16), dp(16), dp(16), dp(16));
                  GradientDrawable halo = round(0xFF1D222D, 48);
                  halo.setStroke(dp(2), 0xFFFFC94D);
                  finger.setBackground(halo);
                  finger.setContentDescription("مزامنة");
                  Waves waves = new Waves(app);
                  waves.setVisibility(View.GONE);
                  slot.addView(finger, new FrameLayout.LayoutParams(dp(88), dp(88), Gravity.CENTER));
                  slot.addView(waves, new FrameLayout.LayoutParams(-1, -1));
                  LinearLayout.LayoutParams sp = new LinearLayout.LayoutParams(-1, dp(100));
                  sp.setMargins(0, dp(8), 0, 0);
                  box.addView(slot, sp);
                  finger.setOnClickListener(v -> sync(state, finger, waves));
                  TextView hint = new TextView(app);
                  hint.setText("اضغط البصمة للمزامنة");
                  hint.setTextColor(0xFF9AA3B2);
                  hint.setGravity(Gravity.CENTER);
                  box.addView(hint);
                  button(row(box), "خيارات المشغّل العائم", this::options);

                  ScrollView scroll = new ScrollView(app);
                  scroll.addView(box);
                  final AlertDialog dialog = new AlertDialog.Builder(app).setView(scroll)
                          .setNegativeButton("تصغير", null)
                          .setNeutralButton("إطفاء", (x, w) -> stop())
                          .setPositiveButton("المشغّل العائم", null).create();
                  dialog.setCanceledOnTouchOutside(false);
                  dialog.setOnDismissListener(x -> {
                      if (open != dialog) return;
                      open = null;
                      stateView = null;
                      listening = false;
                      if (player != null && front && !overlayAllowed())
                          Toast.makeText(app, "الصوت مستمر، اختار نفس الصوتية حتى ترجع لها", Toast.LENGTH_LONG).show();
                      update();
                  });
                  open = dialog;
                  dialog.show();
                  dialog.getWindow().setBackgroundDrawable(round(0xFF141821, 24));
                  dialog.getButton(AlertDialog.BUTTON_POSITIVE).setOnClickListener(v -> {
                      if (overlayAllowed()) dialog.dismiss();
                      else try {
                          app.startActivity(new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                                  Uri.parse("package:" + app.getPackageName())));
                      } catch (Exception e) {
                          Toast.makeText(app, "هالشاشة ما تدعم المشغّل العائم", Toast.LENGTH_LONG).show();
                      }
                  });
                  update();
                }

              private static String label() {
                  if (delay == null) return "";
                  double s = delay.seconds();
                  String t = s < 0.1 ? "مباشر" : String.format(Locale.US, "متأخر %.1f ثانية", s);
                  return delay.paused ? "متوقف مؤقتاً، " + t : t;
              }

              private static void say(String text) {
                  status = text;
                  if (stateView != null) stateView.setText(text);
              }

              private static void release() {
                  listening = false;
                  removeBubble();
                  AlertDialog dialog = open;
                  open = null;
                  stateView = null;
                  if (dialog != null && dialog.isShowing()) {
                      try { dialog.dismiss(); } catch (Exception ignored) { }
                  }
                  if (player != null) player.release();
                  player = null;
                  delay = null;
              }

              static void stop() {
                  release();
                  playing = null;
                  if (ctx != null) ctx.stopService(new Intent(ctx, PlayService.class));
              }

              // The screen is closing; the sound keeps going.
              void detach() {
                  if (open != null) open.dismiss();
                  open = null;
                  stateView = null;
                  listening = false;
              }

              void front(boolean on) {
                  front = on;
                  ui = this;
                  if (on && openOnStart) {
                      openOnStart = false;
                      show();
                  }
                  update();
              }

              private static android.content.SharedPreferences look() {
                  return ctx.getSharedPreferences("bubble", Context.MODE_PRIVATE);
              }

              private void options() {
                  LinearLayout box = new LinearLayout(app);
                  box.setOrientation(LinearLayout.VERTICAL);
                  box.setPadding(dp(20), dp(8), dp(20), 0);

                  TextView t1 = new TextView(app);
                  t1.setText("الشكل");
                  box.addView(t1);
                  final RadioGroup shapes = new RadioGroup(app);
                  String[] names = {"مستطيل", "مربع", "دائرة"};
                  for (int i = 0; i < names.length; i++) {
                      RadioButton r = new RadioButton(app);
                      r.setText(names[i]);
                      r.setId(i + 1);
                      shapes.addView(r);
                  }
                  shapes.check(look().getInt("shape", 0) + 1);
                  box.addView(shapes);

                  TextView t2 = new TextView(app);
                  t2.setText("المكان بالشاشة");
                  box.addView(t2);
                  final Spinner place = new Spinner(app);
                  place.setAdapter(new ArrayAdapter<>(app, android.R.layout.simple_spinner_dropdown_item, new String[]{
                          "مثل ما هو", "أعلى اليسار", "أعلى الوسط", "أعلى اليمين", "وسط اليسار", "وسط الشاشة",
                          "وسط اليمين", "أسفل اليسار", "أسفل الوسط", "أسفل اليمين"}));
                  box.addView(place);

                  final TextView t3 = new TextView(app);
                  t3.setPadding(0, dp(12), 0, 0);
                  box.addView(t3);
                  final SeekBar clear = new SeekBar(app);
                  clear.setMax(70);
                  clear.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
                      @Override
                      public void onProgressChanged(SeekBar bar, int v, boolean user) {
                          t3.setText("وضوح المشغّل: " + (v + 30) + "%");
                      }

                      @Override
                      public void onStartTrackingTouch(SeekBar bar) { }

                      @Override
                      public void onStopTrackingTouch(SeekBar bar) { }
                  });
                  int saved = look().getInt("alpha", 100);
                  t3.setText("وضوح المشغّل: " + saved + "%");
                  clear.setProgress(saved - 30);
                  box.addView(clear);

                  ScrollView scroll = new ScrollView(app);
                  scroll.addView(box);
                  new AlertDialog.Builder(app).setTitle("خيارات المشغّل العائم").setView(scroll)
                          .setNegativeButton("إلغاء", null)
                          .setPositiveButton("حفظ", (d, w) -> {
                              android.content.SharedPreferences.Editor e = look().edit()
                                      .putInt("shape", shapes.getCheckedRadioButtonId() - 1)
                                      .putInt("alpha", clear.getProgress() + 30);
                              int at = place.getSelectedItemPosition() - 1;
                              if (at >= 0) e.putFloat("fx", (at % 3) / 2f).putFloat("fy", (at / 3) / 2f);
                              e.apply();
                              removeBubble();
                              update();
                          }).show();
              }

              private static boolean overlayAllowed() {
                  return android.os.Build.VERSION.SDK_INT < 23 || Settings.canDrawOverlays(ctx);
              }

              private static void update() {
                  if (player == null || !overlayAllowed() || (front && open != null)) removeBubble();
                  else if (bubble == null) addBubble();
              }

              private static void removeBubble() {
                  if (bubble == null) return;
                  ((WindowManager) ctx.getSystemService(Context.WINDOW_SERVICE)).removeView(bubble);
                  bubble = null;
              }

              private static TextView chip(String text) {
                  TextView t = new TextView(ctx);
                  float one = ctx.getResources().getDisplayMetrics().density;
                  t.setText(text);
                  t.setTextColor(Color.WHITE);
                  t.setTextSize(16);
                  t.setGravity(Gravity.CENTER);
                  t.setMinWidth((int) (40 * one));
                  t.setMinHeight((int) (36 * one));
                  return t;
              }

              private static void addBubble() {
                  final Delay d = delay;
                  final float one = ctx.getResources().getDisplayMetrics().density;
                  final WindowManager wm = (WindowManager) ctx.getSystemService(Context.WINDOW_SERVICE);
                  final int shape = look().getInt("shape", 0); // 0 rectangle, 1 square, 2 circle
                  final LinearLayout box = new LinearLayout(ctx);
                  box.setOrientation(LinearLayout.VERTICAL);
                  box.setLayoutDirection(View.LAYOUT_DIRECTION_LTR);
                  box.setGravity(Gravity.CENTER);
                  int pad = (int) (8 * one);
                  box.setPadding(pad, pad, pad, pad);
                  GradientDrawable back = new GradientDrawable();
                  back.setColor(0xFF141821);
                  if (shape == 2) back.setShape(GradientDrawable.OVAL);
                  else back.setCornerRadius(16 * one);
                  back.setStroke((int) Math.max(1, one), 0xFFFFC94D);
                  box.setBackground(back);

                  TextView name = chip(playing.name);
                  name.setTextSize(shape == 0 ? 13 : 11);
                  name.setMinHeight(0);
                  name.setSingleLine(true);
                  name.setEllipsize(android.text.TextUtils.TruncateAt.END);
                  final TextView pause = chip(d.paused ? "▶" : "❚❚");
                  pause.setOnClickListener(v -> {
                      d.paused = !d.paused;
                      pause.setText(d.paused ? "▶" : "❚❚");
                  });
                  TextView close = chip("✕");
                  close.setOnClickListener(v -> stop());
                  LinearLayout top = new LinearLayout(ctx);
                  top.setGravity(Gravity.CENTER);
                  final int width, height;
                  if (shape == 0) {
                      width = (int) (220 * one);
                      height = -2;
                      top.addView(name, new LinearLayout.LayoutParams(0, -2, 1));
                      top.addView(pause);
                      top.addView(close);
                      box.addView(top);
                      box.addView(new Scope(ctx, d), -1, (int) (44 * one));
                  } else {
                      width = height = (int) (132 * one);
                      box.addView(name, new LinearLayout.LayoutParams((int) (80 * one), -2));
                      box.addView(new Scope(ctx, d), (int) (92 * one), (int) (36 * one));
                      top.addView(pause);
                      top.addView(close);
                      box.addView(top);
                  }

                  final WindowManager.LayoutParams lp = new WindowManager.LayoutParams(width, height,
                          android.os.Build.VERSION.SDK_INT >= 26 ? WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY
                                  : WindowManager.LayoutParams.TYPE_PHONE,
                          WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE, PixelFormat.TRANSLUCENT);
                  lp.gravity = Gravity.TOP | Gravity.LEFT;
                  lp.alpha = look().getInt("alpha", 100) / 100f;
                  // position is kept as a share of the free space, so it fits any screen
                  final float freeW = ctx.getResources().getDisplayMetrics().widthPixels - width;
                  final float freeH = ctx.getResources().getDisplayMetrics().heightPixels - (height > 0 ? height : 96 * one);
                  lp.x = (int) (look().getFloat("fx", 0.1f) * freeW);
                  lp.y = (int) (look().getFloat("fy", 0.1f) * freeH);
                  final float[] from = new float[4];
                  box.setOnTouchListener((v, e) -> {
                      if (e.getAction() == MotionEvent.ACTION_DOWN) {
                          from[0] = e.getRawX();
                          from[1] = e.getRawY();
                          from[2] = lp.x;
                          from[3] = lp.y;
                      } else if (e.getAction() == MotionEvent.ACTION_MOVE) {
                          lp.x = (int) (from[2] + e.getRawX() - from[0]);
                          lp.y = (int) (from[3] + e.getRawY() - from[1]);
                          wm.updateViewLayout(box, lp);
                      } else if (e.getAction() == MotionEvent.ACTION_UP
                              && Math.abs(e.getRawX() - from[0]) + Math.abs(e.getRawY() - from[1]) < 12 * one) {
                          if (front) ui.show();
                          else {
                              openOnStart = true;
                              ctx.startActivity(new Intent(ctx, MainActivity.class).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK));
                          }
                          update();
                      }
                      if (e.getAction() == MotionEvent.ACTION_UP)
                          look().edit().putFloat("fx", Math.max(0, Math.min(1, lp.x / freeW)))
                                  .putFloat("fy", Math.max(0, Math.min(1, lp.y / freeH))).apply();
                      return true;
                  });
                  wm.addView(box, lp);
                  bubble = box;
              }

              // Listens to the TV through the mic and finds where the same crowd noise is in the stream.
              private void sync(TextView state, View finger, View waves) {
                  if (android.os.Build.VERSION.SDK_INT >= 23
                          && app.checkSelfPermission(android.Manifest.permission.RECORD_AUDIO) != 0) {
                      app.requestPermissions(new String[]{android.Manifest.permission.RECORD_AUDIO}, 3);
                      state.setText("اسمح بالمايك واضغط مزامنة مرة ثانية");
                      return;
                  }
                  final Delay d = delay;
                  if (d == null || listening) return;
                  listening = true;
                  finger.setVisibility(View.GONE);
                  waves.setVisibility(View.VISIBLE);
                  state.setText("جاري التحضير...");
                  pool.execute(() -> {
                      String message = "ما كدرت أسمع من المايك";
                      AudioRecord rec = null;
                      try {
                          // wait until enough of the stream has been heard to compare with
                          int waited = 0;
                          while (listening && d.frames() < LISTEN + 100) {
                              if (++waited > 60) {
                                  message = "الصوتية ما دا تشتغل، تأكد منها وأعد المحاولة";
                                  throw new IOException("no audio");
                              }
                              long left = (LISTEN + 100 - d.frames()) / 20 + 1;
                              app.runOnUiThread(() -> state.setText("أجمع صوت من الصوتية... " + left));
                              Thread.sleep(1000);
                          }
                          if (!listening) return;
                          d.muted = true;
                          app.runOnUiThread(() -> state.setText("دا أسمع صوت التلفزيون 20 ثانية..."));
                          int min = AudioRecord.getMinBufferSize(RATE, AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT);
                          rec = new AudioRecord(MediaRecorder.AudioSource.MIC, RATE, AudioFormat.CHANNEL_IN_MONO,
                                  AudioFormat.ENCODING_PCM_16BIT, Math.max(min, RATE));
                          rec.startRecording();
                          float[] mic = new float[LISTEN];
                          short[] buf = new short[RATE / 20];
                          for (int f = 0; f < LISTEN && listening; f++) {
                              int got = 0;
                              while (got < buf.length) {
                                  int n = rec.read(buf, got, buf.length - got);
                                  if (n <= 0) throw new IOException("mic");
                                  got += n;
                              }
                              double sum = 0;
                              for (short s : buf) sum += (double) s * s;
                              mic[f] = (float) Math.log(1 + sum / buf.length);
                          }
                          if (!listening) return;
                              double lag = match(mic, d.history());
                          if (lag < 0) message = "ما لگيت تطابق. قرّب الموبايل من التلفزيون، أو الصوت متأخر عن التلفزيون";
                          else {
                              d.set(Math.max(0, lag - 0.4));
                              message = null;
                          }
                      } catch (Exception ignored) {
                      } finally {
                          if (rec != null) rec.release();
                          d.muted = false;
                          listening = false;
                      }
                      final String m = message;
                      app.runOnUiThread(() -> {
                          waves.setVisibility(View.GONE);
                          finger.setVisibility(View.VISIBLE);
                          state.setText(m != null ? m : "تمت المزامنة، " + label());
                      });
                  });
              }

              private static double[] flatten(float[] x) {
                  double[] out = new double[x.length];
                  for (int i = 0; i < x.length; i++) {
                      int a = Math.max(0, i - 40), b = Math.min(x.length, i + 41);
                      double sum = 0;
                      for (int j = a; j < b; j++) sum += x[j];
                      out[i] = x[i] - sum / (b - a);
                  }
                  return out;
              }

              static double match(float[] mic, float[] stream) {
                  double[] m = flatten(mic), s = flatten(stream);
                  int lags = Math.min(s.length - m.length, MAX_DELAY * 20) + 1;
                  if (lags <= 0) return -1;
                  double[] score = new double[lags];
                  int best = 0;
                  for (int k = 0; k < lags; k++) {
                      int start = s.length - m.length - k;
                      double xy = 0, xx = 0, yy = 0;
                      for (int i = 0; i < m.length; i++) {
                          double x = m[i], y = s[start + i];
                          xy += x * y;
                          xx += x * x;
                          yy += y * y;
                      }
                      score[k] = xy / Math.sqrt(xx * yy + 1e-9);
                      if (score[k] > score[best]) best = k;
                  }
                  double second = 0;
                  for (int k = 0; k < lags; k++)
                      if (Math.abs(k - best) > 40) second = Math.max(second, score[k]);
                  return score[best] >= 0.3 && score[best] - second >= 0.05 ? best / 20.0 : -1;
              }

              private static final class Waves extends View {
                  private final Paint p = new Paint(Paint.ANTI_ALIAS_FLAG);
                  private final int[] shades = {0xFFFFC94D, 0xB3FFC94D, 0x66FFC94D};

                  Waves(Context c) { super(c); }

                  @Override
                  protected void onDraw(Canvas c) {
                      float w = getWidth(), h = getHeight(), t = System.currentTimeMillis() % 100000 / 180f;
                      p.setStyle(Paint.Style.STROKE);
                      p.setStrokeWidth(h / 40);
                      for (int k = 0; k < 3; k++) {
                          p.setColor(shades[k]);
                          Path path = new Path();
                          for (int i = 0; i <= 80; i++) {
                              double x = i / 80.0;
                              float y = (float) (h / 2 + Math.sin(Math.PI * x) * Math.sin(x * (10 + 3 * k) - t * (1 + 0.3 * k)) * h * (0.42 - 0.1 * k));
                              if (i == 0) path.moveTo(0, y);
                              else path.lineTo((float) x * w, y);
                          }
                          c.drawPath(path, p);
                      }
                      postInvalidateOnAnimation();
                  }
              }

              // Scrolls by the clock, so it keeps moving when the internet stops.
              private static final class Scope extends View {
                  private static final int BARS = 300; // 15 seconds, one every 50 ms
                  private final Paint p = new Paint(Paint.ANTI_ALIAS_FLAG);
                  private final float[] shown = new float[BARS];
                  private final Delay d;
                  private long seen, last;
                  private int head, empty;
                  private float previous;

                  Scope(Context c, Delay delay) { super(c); d = delay; }

                  private void tick() {
                      long have = d.frames();
                      if (have < seen) seen = 0;
                      if (have - seen > 20) seen = have - 20;
                      float v = 0;
                      if (seen < have) {
                          double rms = Math.sqrt(Math.max(0, Math.exp(d.level(seen++)) - 1));
                          v = (float) Math.max(0.04, Math.min(1, Math.sqrt(rms / 8000)));
                          previous = v;
                          empty = 0;
                      } else if (++empty < 8) v = previous;
                      shown[head] = v;
                      head = (head + 1) % BARS;
                  }

                  @Override
                  protected void onDraw(Canvas c) {
                      long now = android.os.SystemClock.uptimeMillis();
                      if (last == 0 || now - last > BARS * 50) last = now - 50;
                      while (now - last >= 50) {
                          tick();
                          last += 50;
                      }
                      float w = getWidth(), h = getHeight(), one = getResources().getDisplayMetrics().density;
                      float mid = h / 2, step = w / BARS;
                      p.setColor(0xFF0B0D12);
                      c.drawRoundRect(new RectF(0, 0, w, h), 12 * one, 12 * one, p);
                      p.setColor(0xFFFF4D57);
                      c.drawRect(0, mid - one / 2, w, mid + one / 2, p);
                      p.setColor(0xFF8FA3BF);
                      for (int i = 0; i < BARS; i++) {
                          float v = shown[(head + i) % BARS];
                          if (v > 0) c.drawRect(i * step, mid - v * h * 0.3f, i * step + step * 0.7f, mid + v * h * 0.3f, p);
                      }
                      // where we are listening: further left means more delay
                      float x = (float) Math.max(3 * one, Math.min(w - 3 * one, w * (1 - d.seconds() / 15)));
                      p.setColor(Color.WHITE);
                      c.drawRect(x - one, h * 0.18f, x + one, h * 0.82f, p);
                      c.drawCircle(x, h * 0.18f, 3 * one, p);
                      p.setTextSize(10 * one);
                      p.setColor(0xFF9AA3B2);
                      p.setTextAlign(Paint.Align.LEFT);
                      c.drawText("-15 s", 8 * one, h - 6 * one, p);
                      p.setTextAlign(Paint.Align.RIGHT);
                      c.drawText("LIVE", w - 8 * one, h - 6 * one, p);
                      postInvalidateDelayed(50);
                  }
              }
              // Keeps the last two minutes of sound, so it can be played back late.
              private static final class Delay extends BaseAudioProcessor {
                  volatile boolean paused, muted;
                  private short[] ring = new short[0];
                  private long written, lag;
                  private int rate, channels, count;
                  private double sum;
                  private final float[] env = new float[FRAMES];
                  private long envCount;

                  @Override
                  protected AudioProcessor.AudioFormat onConfigure(AudioProcessor.AudioFormat in)
                          throws AudioProcessor.UnhandledAudioFormatException {
                      if (in.encoding != C.ENCODING_PCM_16BIT) throw new AudioProcessor.UnhandledAudioFormatException(in);
                      if (in.sampleRate != rate || in.channelCount != channels) {
                          synchronized (this) {
                              rate = in.sampleRate;
                              channels = in.channelCount;
                              ring = new short[rate * channels * (MAX_DELAY + 1)];
                              written = 0;
                              envCount = 0;
                          }
                      }
                      return in;
                  }

                  @Override
                  public void queueInput(ByteBuffer in) {
                      int n = in.remaining() / 2;
                      ByteBuffer out = replaceOutputBuffer(n * 2);
                      synchronized (this) {
                          if (paused) lag = Math.min(lag + n, (long) rate * channels * MAX_DELAY);
                          int step = rate / 20 * channels;
                          for (int i = 0; i < n; i++) {
                              short s = in.getShort();
                              ring[(int) (written % ring.length)] = s;
                              long at = written - lag;
                              out.putShort(paused || muted || at < 0 ? 0 : ring[(int) (at % ring.length)]);
                              written++;
                              sum += (double) s * s;
                              if (++count >= step) {
                                  env[(int) (envCount++ % FRAMES)] = (float) Math.log(1 + sum / count);
                                  sum = 0;
                                  count = 0;
                              }
                          }
                      }
                      out.flip();
                  }

                  synchronized void set(double seconds) {
                      double s = Math.max(0, Math.min(MAX_DELAY, seconds));
                      lag = (long) (s * rate) * channels;
                  }

                  synchronized double seconds() {
                      return rate == 0 ? 0 : (double) lag / channels / rate;
                  }

                  void shift(double by) { set(seconds() + by); }

                  synchronized long frames() { return envCount; }

                  synchronized float level(long i) { return env[(int) (i % FRAMES)]; }

                  synchronized float[] history() {
                      int n = (int) Math.min(envCount, FRAMES);
                      float[] out = new float[n];
                      for (int i = 0; i < n; i++) out[i] = env[(int) ((envCount - n + i) % FRAMES)];
                      return out;
                  }
              }
          }
          EOF
          cat > app/src/main/java/com/my/sawtiyat/PlayService.java <<'EOF'
          package com.my.sawtiyat;

          import android.app.*;
          import android.content.Intent;
          import android.content.pm.ServiceInfo;
          import android.os.Build;
          import android.os.IBinder;

          // Keeps the sound alive while the app is in the background.
          public class PlayService extends Service {
              @Override
              public int onStartCommand(Intent intent, int flags, int startId) {
                  if (intent != null && "stop".equals(intent.getAction())) {
                      AudioPlayer.stop();
                      stopSelf();
                      return START_NOT_STICKY;
                  }
                  Notification.Builder b;
                  if (Build.VERSION.SDK_INT >= 26) {
                      getSystemService(NotificationManager.class).createNotificationChannel(
                              new NotificationChannel("audio", "الصوتية", NotificationManager.IMPORTANCE_LOW));
                      b = new Notification.Builder(this, "audio");
                  } else b = new Notification.Builder(this);
                  PendingIntent show = PendingIntent.getActivity(this, 0,
                          new Intent(this, MainActivity.class), PendingIntent.FLAG_IMMUTABLE);
                  PendingIntent off = PendingIntent.getService(this, 1,
                          new Intent(this, PlayService.class).setAction("stop"), PendingIntent.FLAG_IMMUTABLE);
                  String name = intent == null ? "" : intent.getStringExtra("name");
                  Notification n = b.setSmallIcon(R.drawable.i_audio).setContentTitle(name)
                          .setContentText("الصوتية تشتغل").setContentIntent(show)
                          .addAction(R.drawable.i_exit, "إطفاء", off).setOngoing(true).build();
                  if (Build.VERSION.SDK_INT >= 29) startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK);
                  else startForeground(1, n);
                  return START_NOT_STICKY;
              }

              @Override
              public IBinder onBind(Intent intent) { return null; }
          }
          EOF
      - run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: Sawtiyat
          path: app/build/outputs/apk/deb/app-deb.apk
          
