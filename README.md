# C Security Fundamentals

[Türkçe](#turkce) · [English](#english)

<a id="turkce"></a>
## Türkçe

C öğrenirken yazdığım alıştırmalar ve küçük uygulamalar. Temel dil konularını ağ ve ikili dosya örnekleriyle çalışıyorum.

### Konular

| Bölüm | İçerik |
| --- | --- |
| [C temelleri](01-c-fundamentals/) | Değişkenler, kullanıcı girdisi, koşullar ve döngüler |
| [Ağ programlama](05-network-programming/) | HTTP durum kodları ve port simülasyonları |
| [İkili dosya analizi](06-binary-analysis/) | Struct kullanımı, DOS başlığı ve PE başlık konumu |

Her bölümün README'sinde alıştırmalar ve ilgili açıklamalar bulunur. Bölüm numaraları [öğrenme yol haritasını](ROADMAP.md) takip eder. Ayrıca bir [Türkçe not şablonu](LEARNING-NOTE-TEMPLATE.md) bulunur.

### Derleme ve çalıştırma

[GCC](https://gcc.gnu.org/) kurulu olmalı. Her C dosyası ayrı bir programdır. Repo kökünden bir alıştırmayı çalıştırmak için:

**Windows / PowerShell**

```powershell
New-Item -ItemType Directory -Force build | Out-Null
gcc -std=c11 -Wall -Wextra -Wpedantic 01-c-fundamentals/exercises/ip-data.c -o build/ip-data.exe
.\build\ip-data.exe
```

**Linux / macOS**

```sh
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic 01-c-fundamentals/exercises/ip-data.c -o build/ip-data
./build/ip-data
```

---

## English

C exercises and small programs from my learning journey. I practice the fundamentals through introductory networking and binary-file examples.

### Topics

| Module | Content |
| --- | --- |
| [C fundamentals](01-c-fundamentals/) | Variables, console input, conditions, and loops |
| [Network programming](05-network-programming/) | HTTP status codes and port simulations |
| [Binary analysis](06-binary-analysis/) | Structs, the DOS header, and the PE header offset |

Each module's README lists its exercises and explanations. Module numbers follow the [learning roadmap](ROADMAP.md). A [Turkish note template](LEARNING-NOTE-TEMPLATE.md) is also included.

### Build and run

Install [GCC](https://gcc.gnu.org/). Each C file is a standalone program. From the repository root, build and run an exercise:

**Windows / PowerShell**

```powershell
New-Item -ItemType Directory -Force build | Out-Null
gcc -std=c11 -Wall -Wextra -Wpedantic 01-c-fundamentals/exercises/ip-data.c -o build/ip-data.exe
.\build\ip-data.exe
```

**Linux / macOS**

```sh
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic 01-c-fundamentals/exercises/ip-data.c -o build/ip-data
./build/ip-data
```
