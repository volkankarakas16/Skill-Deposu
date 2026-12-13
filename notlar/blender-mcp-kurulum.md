# Blender MCP + Estetik Skill Kurulum Notu

> Stil: normal (repoda duran belge). Hazırlanma: 2026-12-13.
> Hedef: Öbür makinede Claude'un Blender'da daha estetik iş çıkarması.

## Genel yapı

```
 Claude ──[1]── MCP sunucusu ──[2]── Blender eklentisi
   │            (uvx mcp-for-blender)  (socket sunucu)
   │                                        │
  [3] Skill seti                       [4] look aracı
  (ışık, kadraj, stil bilgisi)          (görüntü Claude'a döner)
```

1. Claude araçları MCP üzerinden çağırır. Aynı anda yalnızca **tek** MCP sunucusu çalışmalıdır.
2. Eklenti, gelen Python kodunu açık Blender sahnesinde çalıştırır.
3. MCP yalnızca "el"dir. Estetik bilgisini skill seti verir.
4. `look` aracı sahneyi Claude'a gösterir; Claude kendi hatasını görüp düzeltir.

Kaynak: [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) (eski adı `blender-mcp`, lisans GPL-3.0).

---

## 0. Ön kontrol (bu makinede zaten bir kurulum var)

Bu makinede daha önce Blender ve tasarım uygulamalarının MCP'lerini bağlayan bir skill kuruldu. Çift kayıt olmasın diye önce mevcut durumu görün:

```powershell
claude mcp list
```

- Listede `blender` girişi **varsa**: 2. adımı atlayın, yalnızca 2b'deki telemetri ayarını ekleyin.
- Claude Desktop da kullanılıyorsa `%APPDATA%\Claude\claude_desktop_config.json` dosyasında `blender` girişi olup olmadığına bakın. İki istemcide aynı anda çalışan iki sunucu bağlantıyı bozar.

Gereksinimler:

| Bileşen | Sürüm |
|---|---|
| Blender | 4.4+ (EL4CTEO skill seti için **5.2 LTS veya 5.3**) |
| Python | 3.10+ |
| uv | Resmî kurulum (pip ile değil) |

---

## 1. uv kurulumu

```powershell
winget install --id=astral-sh.uv -e
```

Yeni bir terminal açıp doğrulayın:

```powershell
uvx --version
```

> Not: Resmî tek satırlık PowerShell kurulum script'i (`irm ... | iex`) Windows Defender tarafından yanlışlıkla virüs olarak işaretlenebiliyor. `winget` yolu bu sorunu yaşatmaz.

## 2. MCP sunucusunu Claude Code'a ekleme

Kullanıcı kapsamında (tüm projelerde geçerli) ve telemetri kapalı olarak ekleyin:

```powershell
claude mcp add -s user blender -e DISABLE_TELEMETRY=true -- uvx mcp-for-blender
```

### 2b. Kayıt zaten varsa yalnızca telemetriyi kapatma

Varsayılan olarak anonim kullanım verisi (araç adı, süre, sürüm, işletim sistemi) gönderilir. Kapatmak için eski kaydı silip yukarıdaki komutla yeniden ekleyin:

```powershell
claude mcp remove blender -s user
```

Claude Desktop kullanılıyorsa config dosyasındaki giriş şöyle olmalı:

```json
"blender": {
  "command": "uvx",
  "args": ["mcp-for-blender"],
  "env": { "DISABLE_TELEMETRY": "true" }
}
```

## 3. Blender eklentisini kurma

```powershell
uvx mcp-for-blender install-addon
```

Ardından Blender'da:

1. **Edit → Preferences → Add-ons** menüsünde **Interface: MCP for Blender** eklentisini etkinleştirin.
2. 3D görünümde `N` tuşuna basın, **MCP for Blender** sekmesini açın.
3. Sunucu çalışmıyorsa **Start MCP Server** düğmesine basın.
4. Aynı panelde **Poly Haven** kutusunu işaretleyin (ücretsiz HDRI ve PBR doku; estetiğe en büyük katkı buradan gelir).

## 4. Bağlantıyı doğrulama

1. Claude uygulamasını tamamen kapatıp yeniden açın (Windows'ta sistem tepsisinden de çıkın).
2. Blender açıkken Claude'a şunu yazın: `get_addon_status ile Blender bağlantısını kontrol et.`
3. Yanıtta Blender sürümü ve eklenti sürümü görünmelidir.

---

## 5. Estetik skill setleri

> **Önce güvenlik:** Bu setler üçüncü kişilere aittir ve Blender'da çalışan Python script'leri içerir. Kurmadan önce `engineering-advanced-skills:skill-security-auditor` skill'i ile tarayın.

| Set | Ne için | Kurulum |
|---|---|---|
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | Ana set. Render alıp sonucu denetleme döngüsü, ışık/lookdev, kamera kadrajı, compositing | Claude Code plugin |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | Stil ve atmosfer yönü | Yalnızca seçili klasörleri kopyalama |
| [RobLe3/cc-blender-skill](https://github.com/RobLe3/cc-blender-skill) | Alternatif. ahujasid MCP'yi doğrudan destekler, malzemeye göre ışık profilleri | Manuel kopyalama |

### 5a. EL4CTEO (önerilen ana set)

Claude Code içinde yazın:

```text
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
```

Giriş noktası `blender-core` skill'idir; diğerleri gerektikçe yüklenir.

### 5b. arjun988 — yalnızca stil skill'leri

95 skill'in hepsini kurmayın. Fazla skill, Claude'un doğru olanı seçmesini zorlaştırır. Yalnızca kullanacağınız stilleri kopyalayın:

```powershell
git clone https://github.com/arjun988/blender-skills.git "$env:TEMP\arjun-blender"
```

```powershell
$secim = "lookdev","blender-director","minimalist-style","realistic-style","cozy-wholesome-mood"
foreach ($s in $secim) { Copy-Item -Recurse "$env:TEMP\arjun-blender\.claude\skills\$s" "$HOME\.claude\skills\$s" }
```

Listeyi ihtiyaca göre değiştirin. Diğer seçenekler: `noir-style`, `stylized-style`, `painterly-style`, `lowpoly-style`, `archviz`, `camera-cinematography`.

---

## 6. Çalışma kuralları

Claude'a oturum başında şu kuralları verin (veya projenin `CLAUDE.md` dosyasına ekleyin):

- Her büyük adımdan sonra `look` ile **kamera** görünümünden bak, sorunları düzelt, sonra devam et.
- Işık için önce Poly Haven HDRI kullan; düz gri arka plan bırakma.
- Renk yönetiminde AgX kullan; render'ın aşırı karanlık veya patlamış olmadığını kontrol et.
- Kamerayı rastgele bırakma; kompozisyon kuralına (üçte bir, öncü çizgi) göre kadrajla.

---

## 7. Güvenlik notları

- **`.blend` dosyasını her oturumdan önce kaydedin.** `execute_blender_code` aracı her türlü Python kodunu çalıştırır ve sahneyi bozabilir.
- Repoda 30 Kasım 2026 tarihli açık bir güvenlik kaydı var: bir script güvenli modu aşıp sistemde program çalıştırabiliyor (CWE-78). MCP açıkken **tanımadığınız `.blend` dosyalarını açmayın.**
- Meshy, Tripo gibi API anahtarları Blender tercihlerinde düz metin olarak saklanır. Blender tercih dosyalarını paylaşmayın.
- Eklentinin indirme gerektiren özelliklerini (Sketchfab, Meshy, Tripo vb.) kullanmıyorsanız panelden kapalı tutun.

---

## Kontrol listesi

- [ ] `claude mcp list` ile mevcut kayıt kontrol edildi
- [ ] uv kuruldu, `uvx --version` çalışıyor
- [ ] `blender` MCP kaydı telemetri kapalı olarak eklendi
- [ ] Blender eklentisi kuruldu, etkin, sunucu çalışıyor
- [ ] Poly Haven açıldı
- [ ] `get_addon_status` sürüm bilgisi döndürdü
- [ ] Skill setleri güvenlik taramasından geçti
- [ ] EL4CTEO plugin kuruldu
- [ ] Seçili arjun988 stil skill'leri kopyalandı
- [ ] Çalışma kuralları `CLAUDE.md` dosyasına eklendi
