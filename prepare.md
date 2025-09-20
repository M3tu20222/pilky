Şunu dedin:
İlkokul öğrencilerine yönelik database entegreli vercel'de yayımlanacak, app router kullanan react nextjs, arabirimi ile öğrencilere oyunlaştırma tarzında istatistiklerin de kullanıcıya gösterildiği kolay orta zor tiplerinde toplama çıkarma işlemleri yaptırtan bir site için Specification Blueprint Roadmap Flowchart Hazırla. Örneğin 50 soru doğru cevaplayan azimli amatematikçi gibi etiketler mutlaka verilmeli
ChatGPT:
GPT-5 Pro talebi
Reasoned for 6m 44s

Aşağıda; Vercel’de yayımlanacak, App Router kullanan React/Next.js tabanlı, veritabanı entegreli, ilkokul öğrencilerine toplama–çıkarma çalıştıran ve oyunlaştırma + istatistik içeren siteniz için kapsamlı bir Specification + Blueprint + Roadmap + Flowchart dokümanı bulacaksınız. Örnek rozet/etiketler (örn. “Azimli Matematikçi” – toplam 50 doğru) ayrıntılı olarak tanımlanmıştır.

1) Ürün Özeti (Specification)

Amaç:
1–4. sınıf seviyesinde öğrencilerin toplama/çıkarma pratiğini, eğlenceli bir arayüz ve oyunlaştırma unsurlarıyla düzenli hale getirmek.

Kapsam (MVP):

Zorluklar: Kolay / Orta / Zor / Adaptif

İşlem türleri: Toplama, Çıkarma

Oyunlaştırma: puan, seri (streak), rozet/etiket, XP/level (opsiyonel)

İstatistikler: doğruluk %, toplam doğru/yanlış, ortalama cevap süresi, en uzun seri, zorluk/işlem bazlı performans

Oturum mantığı: 10–20 soruluk oturumlar (esnek); adaptif modda zorluk dinamik artar/azalır

Hesap türleri: Öğrenci profili (takma ad + 4 haneli PIN), velinin e-posta ile yönetimi (opsiyonel)

Dağıtım: Vercel

Veritabanı: Vercel Postgres (Prisma/Drizzle ile)

Kimlik doğrulama: Auth.js (NextAuth); “Çocuk Modu” için PIN akışı

Hedef kitle: İlkokul öğrencisi, veli/öğretmen (opsiyonel istatistik görüntüleme).

2) Oyunlaştırma Tasarımı
2.1 Zorluk seviyeleri

Kolay: 0–20; tek haneli ağırlıklı; elde/borç yok

Orta: 0–100; iki haneli; %40–60 elde/borç içerebilir

Zor: 0–999; üç haneli; elde/borç sıklıkla

Adaptif: Son 5–10 sorunun doğruluk ve süre ortalamasına göre zorluk +/-1 kademe ayarlanır.

2.2 Puanlama

Baz puan: Kolay +5, Orta +10, Zor +15

Hız bonusu: <5 sn +3; 5–10 sn +1; >10 sn +0

Yanlış cezası: Kolay −1, Orta −2, Zor −3

Seri (streak) bonusu: mevcut seri kadar +X (örn. 7. doğru = +7)

Puan = Baz + Hız + Seri − Ceza

2.3 Rozet/Etiketler (Örnek Katalog)

Her rozet; kod, başlık, koşul ve ikon ile tanımlıdır.

first_correct – İlk Adım: İlk doğru cevap.

ten_in_a_row – Hata Yok: Art arda 10 doğru.

fast_thinker – Yıldırım Hızı: 3 saniyenin altında arka arkaya 10 soru.

streak_20 – Seri Usta: 20+ seri.

add_master_30 – Süper Toplayıcı: Toplamada 30 doğru.

sub_master_30 – Çıkarma Ustası: Çıkarmada 30 doğru.

fifty_total_correct – Azimli Matematikçi: Toplam 50 doğru (öğrencinin mutlak toplamı).

hard_mode_25 – Zor’un Efendisi: Zor seviyede 25 doğru.

daily_7 – Haftayı Tamamla: 7 gün üst üste çalış.

accuracy_95 – Keskin Nişancı: Bir oturumda ≥%95 doğruluk (min 20 soru).

Not: Katalog JSON olarak Edge Config’te saklanabilir; koşullar sunucu tarafında değerlendirilir.

3) Teknik Mimari (Blueprint)

Stack

Next.js 14+ (App Router, RSC) + TypeScript

Auth.js (NextAuth) – e-posta giriş (veli) + çocuk profili PIN

Vercel Postgres + Prisma ORM

UI: Tailwind CSS + Headless UI/Radix (erişilebilir bileşenler)

Server Actions +/veya Route Handlers (app/api/.../route.ts)

Analitik & Hata izleme: Vercel Analytics, Sentry (opsiyonel)

Cron: Vercel Cron (haftalık özet/leaderboard)

Dizin Yapısı (özet)

app/
  (marketing)/page.tsx
  login/page.tsx
  pin/page.tsx
  dashboard/page.tsx
  practice/[mode]/page.tsx         // normal | timed | adaptive
  api/
    question/route.ts               // GET: soru üret
    attempt/route.ts                // POST: cevap kaydet, puan/rozet hesapla
    stats/route.ts                  // GET: özet/istatistik
    badges/route.ts                 // GET: rozet listesi
components/
  QuestionCard.tsx
  StatsWidgets/
  BadgeToast.tsx
  ProgressBar.tsx
lib/
  auth.ts
  db.ts
  generateQuestion.ts
  scoring.ts
  achievements.ts
styles/
prisma/
  schema.prisma

4) Veritabanı Şeması (Prisma – örnek)
// prisma/schema.prisma
datasource db { provider = "postgresql"; url = env("DATABASE_URL") }
generator client { provider = "prisma-client-js" }

enum UserRole { STUDENT PARENT ADMIN }
enum Difficulty { EASY MEDIUM HARD ADAPTIVE }
enum Operation { ADD SUB }
enum PracticeMode { NORMAL TIMED ADAPTIVE }

model User {
  id           String        @id @default(cuid())
  email        String?       @unique
  role         UserRole      @default(STUDENT)
  createdAt    DateTime      @default(now())
  profiles     ChildProfile[]
}

model ChildProfile {
  id           String           @id @default(cuid())
  userId       String
  displayName  String
  pin          String           @db.VarChar(4)
  grade        Int?
  createdAt    DateTime         @default(now())
  user         User             @relation(fields: [userId], references: [id], onDelete: Cascade)
  sessions     PracticeSession[]
  attempts     Attempt[]
  achievements UserAchievement[]
  summaries    DailySummary[]
  @@index([userId])
}

model PracticeSession {
  id           String       @id @default(cuid())
  profileId    String
  difficulty   Difficulty
  mode         PracticeMode
  startedAt    DateTime     @default(now())
  endedAt      DateTime?
  totalPoints  Int          @default(0)
  correctCount Int          @default(0)
  wrongCount   Int          @default(0)
  profile      ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  attempts     Attempt[]
  @@index([profileId, startedAt])
}

model Attempt {
  id          String       @id @default(cuid())
  profileId   String
  sessionId   String
  a           Int
  b           Int
  op          Operation
  difficulty  Difficulty
  response    Int
  correct     Boolean
  timeMs      Int
  createdAt   DateTime     @default(now())
  session     PracticeSession @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  profile     ChildProfile    @relation(fields: [profileId], references: [id], onDelete: Cascade)
  @@index([profileId, createdAt])
}

model Achievement {
  id          String   @id @default(cuid())
  code        String   @unique
  title       String
  description String
  icon        String
  condition   Json     // kural tanımı
}

model UserAchievement {
  id            String       @id @default(cuid())
  profileId     String
  achievementId String
  awardedAt     DateTime     @default(now())
  profile       ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  achievement   Achievement  @relation(fields: [achievementId], references: [id], onDelete: Cascade)
  @@unique([profileId, achievementId])
}

model DailySummary {
  id             String       @id @default(cuid())
  profileId      String
  date           DateTime     @db.Date
  questionsTotal Int          @default(0)
  correct        Int          @default(0)
  totalPoints    Int          @default(0)
  streakCount    Int          @default(0)
  profile        ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  @@unique([profileId, date])
}

5) API Sözleşmeleri (Route Handlers)

GET /api/question?mode=normal&difficulty=easy&op=add
Yanıt:

{
  "id": "q_seed_abc",             // istemci için geçici id
  "a": 17, "b": 8, "op": "ADD",
  "difficulty": "EASY"
}


POST /api/attempt
İstek:

{
  "sessionId": "sess_123",
  "profileId": "p_1",
  "question": { "a": 17, "b": 8, "op": "ADD", "difficulty": "EASY" },
  "response": 25,
  "timeMs": 4200
}


Yanıt:

{
  "correct": true,
  "pointsAwarded": 15,
  "streak": 5,
  "newBadges": [{ "code": "fifty_total_correct", "title": "Azimli Matematikçi" }],
  "next": { "suggestedDifficulty": "MEDIUM" }
}


GET /api/stats?profileId=...&range=7d
Özet: doğruluk %, toplam, ort. süre, en uzun seri, haftalık ısı haritası.

GET /api/badges – rozet kataloğu.

Server Actions alternatifi: startSession, submitAnswer, endSession, fetchStats.

6) Örnek İş Mantığı
6.1 Soru Üretimi (lib/generateQuestion.ts)

Kolay (ADD): a∈[0,10], b∈[0,10], (a+b)<20, carry yok

Kolay (SUB): a∈[0,20], b∈[0,a], borrow yok

Orta (ADD/SUB): 2 haneli; carry/borrow olasılığı %50

Zor: 3 haneli; carry/borrow olasılığı %80

Adaptif: son N soruda doğruluk ≥80% & ort. süre <8sn ise zorluk ↑; tersi ↓

6.2 Puan & Rozet Hesaplama (lib/scoring.ts, lib/achievements.ts)

Puan formülü (yukarıda) + günlük/oturum toplulaştırma

Rozet kuralları, condition JSON ile değerlendirilir. Örn:

{
  "code": "fifty_total_correct",
  "title": "Azimli Matematikçi",
  "description": "Toplam 50 doğru cevap.",
  "condition": { "type": "TOTAL_CORRECT", "gte": 50 },
  "icon": "🔥"
}

7) UI/UX İlkeleri

Büyük hedefler, tek görev odaklı ekran (tek soru = tek kart).

Gürültüsüz renk paleti, dikkat dağıtmayan animasyon.

Klavye/ekran klavyesi desteği, büyük butonlar.

Okunabilir tipografi ve yüksek kontrast.

Erişilebilirlik (a11y): ARIA etiketleri, odak halkası, ekran okuyucu uyumu.

Ödül anı: Doğru cevapta BadgeToast ve konfeti (hafif).

İstatistikler: basit grafikler (haftalık doğru sayısı, seri, ort. süre).

8) Akış Şemaları (Flowcharts)
8.1 Soru Çözüm Akışı
flowchart TD
  A[Oturumu Başlat] --> B{Mod Seçimi}
  B -->|Normal/Timed| C[Zorluk Seçimi]
  B -->|Adaptif| D[Son Performansı Yükle]
  C --> E[generateQuestion()]
  D --> E
  E --> F[Öğrenci Cevabı]
  F --> G{Cevap Doğru mu?}
  G -->|Evet| H[Skor & Streak ↑]
  G -->|Hayır| I[Ceza & Streak=0]
  H --> J[Rozet Değerlendir]
  I --> J
  J --> K{Oturum Bitti mi?}
  K -->|Hayır| E
  K -->|Evet| L[Özet & İstatistik Ekranı]

8.2 Rozet Hesaplama
flowchart TD
  A[Attempt Kaydı] --> B[Profil Kümülatifleri Güncelle]
  B --> C{Koşul Motoru}
  C -->|Sağlanıyor| D[UserAchievement Ekle]
  C -->|Sağlanmıyor| E[No-op]
  D --> F[Bildirim (BadgeToast)]

8.3 Veritabanı (ER) – özet
erDiagram
  User ||--o{ ChildProfile : has
  ChildProfile ||--o{ PracticeSession : starts
  PracticeSession ||--o{ Attempt : contains
  ChildProfile ||--o{ Attempt : makes
  Achievement ||--o{ UserAchievement : awarded
  ChildProfile ||--o{ UserAchievement : has
  ChildProfile ||--o{ DailySummary : rollsup

9) Örnek Kod Parçaları
9.1 Route Handler – Soru Üretimi
// app/api/question/route.ts
import { NextResponse } from "next/server";
import { generateQuestion } from "@/lib/generateQuestion";

export async function GET(req: Request) {
  const { searchParams } = new URL(req.url);
  const mode = (searchParams.get("mode") ?? "normal") as "normal"|"timed"|"adaptive";
  const difficulty = (searchParams.get("difficulty") ?? "easy") as "easy"|"medium"|"hard"|"adaptive";
  const op = (searchParams.get("op") ?? "add") as "add"|"sub";

  const q = generateQuestion({ mode, difficulty, op });
  return NextResponse.json(q);
}

9.2 Server Action – Cevap Kaydetme
// app/actions/submitAnswer.ts
"use server";
import { db } from "@/lib/db";
import { calcPoints, evaluateBadges } from "@/lib/scoring";

export async function submitAnswer(input: {
  sessionId: string; profileId: string;
  a: number; b: number; op: "ADD"|"SUB";
  difficulty: "EASY"|"MEDIUM"|"HARD"|"ADAPTIVE";
  response: number; timeMs: number;
}) {
  const correct = (input.op === "ADD" ? input.a + input.b : input.a - input.b) === input.response;

  const points = calcPoints({ correct, difficulty: input.difficulty, timeMs: input.timeMs });
  const attempt = await db.attempt.create({ data: { ...input, correct }});

  // oturum toplamlarını güncelle
  await db.practiceSession.update({
    where: { id: input.sessionId },
    data: {
      totalPoints: { increment: points },
      correctCount: { increment: correct ? 1 : 0 },
      wrongCount: { increment: correct ? 0 : 1 },
    }
  });

  const newBadges = await evaluateBadges(input.profileId);

  return { correct, pointsAwarded: points, newBadges };
}

9.3 Bileşen – Soru Kartı (özet)
// components/QuestionCard.tsx
"use client";
import { useState, useTransition } from "react";
import { submitAnswer } from "@/app/actions/submitAnswer";

export function QuestionCard({ sessionId, profileId, q }: any) {
  const [answer, setAnswer] = useState("");
  const [pending, startTransition] = useTransition();

  const onSubmit = () => {
    startTransition(async () => {
      await submitAnswer({
        sessionId, profileId,
        a: q.a, b: q.b, op: q.op,
        difficulty: q.difficulty,
        response: Number(answer), timeMs: q.elapsed
      });
      // TODO: yeni soruyu çek, UI'yi güncelle
    });
  };

  return (
    <div className="rounded-xl border p-6">
      <div className="text-3xl font-bold text-center">
        {q.a} {q.op === "ADD" ? "+" : "−"} {q.b} = ?
      </div>
      <input
        className="mt-4 w-full rounded border px-4 py-3 text-2xl"
        inputMode="numeric"
        value={answer}
        onChange={(e) => setAnswer(e.target.value)}
        aria-label="Cevap alanı"
      />
      <button className="mt-3 w-full rounded bg-blue-600 px-4 py-3 text-white text-xl"
              disabled={pending}
              onClick={onSubmit}>
        Cevapla
      </button>
    </div>
  );
}

10) Güvenlik, Gizlilik, Erişilebilirlik

KVKK/çocuk verisi: Minimum veri; takma ad + PIN. Velinin e-posta hesabı ile onay.

Parola/PIN: PIN yalnız sunucuda bcrypt ile hash’lenir.

Ortam değişkenleri: DATABASE_URL, NEXTAUTH_SECRET, sağlayıcı anahtarları (Vercel Env).

Rate limiting: Oturum açma ve /api/attempt için IP+profil bazlı limit.

A11y: Form etiketleri, odak yönetimi, klavye ile tam kullanım.

Yerelleştirme: TR varsayılan; i18n altyapısı (opsiyonel).

11) Gözlemlenebilirlik & Analitik

Vercel Analytics: sayfa/oturum akışı.

Özel eventler: attempt_submitted, badge_awarded, session_completed.

Sentry: ön/arka uç hata raporu.

Cron özetleri: günlük DailySummary yazımı, haftalık “mini bülten” (veliye opsiyonel e-posta).

12) Test Planı

Unit: generateQuestion, calcPoints, rozet koşulları.

Integration: /api/attempt → DB etkileri, rozet kazanımı.

E2E (Playwright): Oturum başlat → 5 soru → özet ekranı.

Performans: 95. yüzdelik etkileşim < 100ms render; API ısı haritası.

Erişilebilirlik: axe denetimleri, klavye navigasyonu.

13) Vercel Yerleşim (Deployment)

Build: Next.js (App Router).

Runtime: API’lar için runtime: "nodejs" (DB bağlantısı için güvenli).

Edge Config: sabit rozet kataloğu, zorluk parametreleri.

Vercel Postgres: bağlantı havuzu + Prisma Migration.

Vercel Cron: günlük özet toplulaştırma, haftalık liderlik tablosu (opsiyonel).

14) Roadmap (Aşama Bazlı)

Aşama 1 — Çekirdek

Proje iskeleti, Auth.js + PIN, Vercel Postgres, Prisma schema

Soru üretimi + cevaplama akışı (Normal mod)

Basit istatistik kartları

Aşama 2 — Oyunlaştırma

Puan/seri sistemi, rozet motoru + bildirim

“Azimli Matematikçi” ve diğer rozetlerin devreye alınması

İlerleme çubuğu, XP/level (opsiyonel)

Aşama 3 — Adaptif & Zamanlı

Adaptif modun performans temelli ayarı

Timed (süre yarış) modu

Hız bonusu & süre ölçümü

Aşama 4 — Gösterge Paneli & Analitik

Gelişmiş istatistikler (haftalık ısı haritası, işlem/zorluk kırılımı)

Veli/öğretmen görünümü (salt-okunur raporlar)

E2E testleri ve Sentry/Analytics entegrasyonu

Aşama 5 — İyileştirmeler

Erişilebilirlik sertleştirme, mobil PWA

Lokal önbellek/çevrimdışı (kısıtlı)

Liderlik tablosu / sınıf kodu (opsiyonel)

15) Örnek Rozet Listesi (hazır kullanım)
Kod	Başlık	Koşul
first_correct	İlk Adım	1 doğru
fifty_total_correct	Azimli Matematikçi	Toplam ≥50 doğru
ten_in_a_row	Hata Yok	Art arda 10 doğru
fast_thinker	Yıldırım Hızı	<3 sn’de 10 doğru
streak_20	Seri Usta	Seri ≥20
add_master_30	Süper Toplayıcı	Toplamada ≥30 doğru
sub_master_30	Çıkarma Ustası	Çıkarmada ≥30 doğru
hard_mode_25	Zor’un Efendisi	Zor seviyede ≥25 doğru
daily_7	Haftayı Tamamla	7 gün üst üste çalış
accuracy_95	Keskin Nişancı	Bir oturumda ≥%95 doğruluk (≥20 soru)

Arayüzde bu rozetler etiket olarak da görünür (profil kartında “etiketlerim”).

16) Kabul Kriterleri (MVP)

Öğrenci oturum başlatır, en az 10 soru çözer, puan/seri gerçek zamanlı artar.

İstatistik kartı: toplam soru, doğruluk %, ort. süre, en uzun seri doğru gösterilir.

Azimli Matematikçi dâhil en az 5 rozet koşula göre tetiklenir.

Veriler profil bazında izlenir ve tekrar girişte korunur.

Uygulama Vercel üzerinde, gizli anahtarlar Env olarak ayarlı çalışır.

Bu doküman; geliştirmeyi doğrudan başlatabileceğiniz şekilde uçtan uca çizgiyi belirler. İsterseniz bir sonraki adımda Prisma migration’ları, başlangıç rozet seed script’i ve generateQuestion/calcPoints fonksiyonlarının tam örneklerini de çıkarıp gönderebilirim.

Şunu dedin:
Teşekkürler, adaptif yapı kurmalıyız, çarpma bölme işlemleri de ekleyelim, projenin ilerleyen safhalarında saat hesapları (kadranlı - dijital) da ekleyeceğiz ve üyelikleri ikinci aydan sonra ücretli üyeliğe geçireceğiz. Bu mantıkta gerekli güncellemeleri yapar mısın
ChatGPT:
GPT-5 Pro talebi
Reasoned for 5m 16s

Harika — talebiniz doğrultusunda dokümanı adaptif yapı, çarpma/bölme işlemleri, ilerleyen safhalarda saat (kadranlı & dijital) çalışmaları ve 2. aydan sonra ücretli üyeliğe geçiş (abonelik) olacak şekilde yeniledim. Aşağıda; güncellenmiş Specification + Blueprint + Roadmap + Flowchart ve gerekli DB/API/iş mantığı değişiklikleri yer alıyor.

⏱️ Hızlı Özet — Neler Değişti?

İşlem yelpazesi genişledi: Toplama/çıkarma yanına çarpma (×) ve bölme (÷) eklendi; “Karışık” mod geldi.

Adaptif motor artık beceri-bazlı (skill-based) çalışıyor: ADD, SUB, MUL, DIV için ayrı ustalık (mastery) takibi (hız + doğruluk).

Saat Modülleri (gelecek aşama):

Kadranlı okuma, dijital okuma, dönüştürme (12↔24), süre ekleme/çıkarma, iki zaman arası fark.

Ücretlendirme / Abonelik: Kullanıcı kayıt olduğunda 60 gün deneme; 2. aydan (60. günden) sonra devam için ücretli üyelik gerekiyor. Stripe Billing ile entegre.

Veritabanı & API güncellemeleri: Yeni enum’lar, SkillMastery, Subscription, Plan tabloları; Attempt genişledi (topic/clock).

Rozet/Etiket kataloğu çarpma/bölme ve (ileride) saat görevlerini kapsayacak şekilde zenginleştirildi.

1) Ürün Özeti (Güncel Specification)

Amaç: 1–4. sınıf seviyesinde dört işlem (ADD/SUB/MUL/DIV) ve (ileride) saat becerilerinde adaptif pratik, eğlenceli oyunlaştırma ve açık istatistiklerle kalıcı öğrenme.

Kapsam (MVP+):

Modlar: Normal, Süreli (Timed), Adaptif, Karışık (Mixed)

İşlemler: Toplama, Çıkarma, Çarpma, Bölme

Saat (gelecek): Kadranlı/Dijital okuma, dönüştürme, süre ekleme/çıkarma, fark hesaplama

Oyunlaştırma: Puan, seri (streak), rozet/etiket, XP/level (opsiyonel)

İstatistik: İşlem-bazlı doğruluk, ort. süre, en uzun seri, haftalık ısı haritası; beceri ustalık skoru

Abonelik: 60 gün deneme → ücretli (Stripe)

Dağıtım: Vercel (App Router + Server Actions)

Veritabanı: Vercel Postgres + Prisma/Drizzle

2) Oyunlaştırma & Adaptif Tasarım (Güncel)
2.1 Zorluk seviyeleri

Kolay: Tek haneli (ADD/SUB); 1×1 çarpım; bölmede küçük çarpım tablosu (1–5) ve kalansız.

Orta: İki haneli (ADD/SUB), 2×1 veya 1×2 çarpma; bölmede kalansız 2–9 bölücüler.

Zor: Üç haneli (ADD/SUB), 2×2 çarpma (sınırlı), bölmede 3 haneli / 1 haneli kalansız.

Adaptif: Her beceri için ustalık (level 0–10), son N cevaba göre (doğruluk + süre) dinamik zorluk ayarı.

Not (ilkokul seviyesi): Bölme için varsayılan kalansız oluşturma. (Gelecekte “kalanlı bölme” opsiyonel.)

2.2 Puanlama (revize)

Baz puan zorluk ve işlem karmaşıklığına göre:

Kolay: +5 (ADD/SUB), +6 (MUL/DIV)

Orta: +10 (ADD/SUB), +12 (MUL/DIV)

Zor: +15 (ADD/SUB), +18 (MUL/DIV)

Hız bonusu: <5 sn +3; 5–10 sn +1; >10 sn +0

Yanlış cezası: Kolay −1, Orta −2, Zor −3

Seri bonusu: +streak

2.3 Yeni Rozet/Etiket Örnekleri

mul_master_30 – Çarpma Şampiyonu: Çarpmada 30 doğru.

div_master_30 – Bölme Bilgesi: Bölmede 30 doğru.

tables_5x – Tablo Avcısı: 1–5 çarpım tablosunda 100% doğrulukla 20 soru.

mix_wizard_50 – Karışık Usta: Karışık modda art arda 50 doğru.

(Saat modülü gelince) clock_reader_analog – Saat Gözlemcisi: 10 kadranlı okuma doğru.

Var olanlar korunur: Azimli Matematikçi (50 toplam doğru) vb.

3) Teknik Mimari (Güncel Blueprint)

Stack (ekler):

Stripe Billing (Checkout + Customer Portal + Webhook)

Subscription Gate (Server Actions + middleware)

Skill motoru: Beceri bazlı ustalık ve adaptasyon

Dizin Yapısı (eklemeler):

app/
  settings/billing/page.tsx          // veli için faturalandırma
  (practice)/mixed/page.tsx
  api/
    billing/checkout/route.ts        // Stripe Checkout
    billing/portal/route.ts          // Stripe Customer Portal
    stripe/webhook/route.ts          // Stripe webhook
lib/
  adaptivity.ts                       // beceri ustalığı hesaplama
  billing.ts                          // abonelik kontrol yardımcıları
  generateQuestion.ts                 // ARITHMETIC
  generateClockQuestion.ts            // TIME (gelecek)
  mastery.ts                          // SkillMastery CRUD
middleware.ts                         // abonelik geçidi

4) Veritabanı Şeması — Güncellenmiş Prisma

Aşağıda tam güncel şema örneği (öncekini kapsar + yeni alanlar). Gerekirse migrasyon notları da aşağıda.

// prisma/schema.prisma
datasource db { provider = "postgresql"; url = env("DATABASE_URL") }
generator client { provider = "prisma-client-js" }

enum UserRole { STUDENT PARENT ADMIN }
enum Difficulty { EASY MEDIUM HARD ADAPTIVE }
enum Topic { ARITHMETIC TIME }
enum Operation { ADD SUB MUL DIV }        // ARITHMETIC için
enum PracticeMode { NORMAL TIMED ADAPTIVE MIXED }
enum SubscriptionStatus { NONE TRIAL ACTIVE PAST_DUE CANCELED }

model User {
  id                String          @id @default(cuid())
  email             String?         @unique
  role              UserRole        @default(PARENT)
  createdAt         DateTime        @default(now())
  stripeCustomerId  String?
  subscriptions     Subscription[]
  profiles          ChildProfile[]
}

model ChildProfile {
  id           String           @id @default(cuid())
  userId       String
  displayName  String
  pin          String           @db.VarChar(4)
  grade        Int?
  createdAt    DateTime         @default(now())
  user         User             @relation(fields: [userId], references: [id], onDelete: Cascade)
  sessions     PracticeSession[]
  attempts     Attempt[]
  achievements UserAchievement[]
  summaries    DailySummary[]
  mastery      SkillMastery[]
  @@index([userId])
}

model PracticeSession {
  id           String       @id @default(cuid())
  profileId    String
  topic        Topic        @default(ARITHMETIC)
  operation    Operation?   // Topic=TIME ise null
  difficulty   Difficulty
  mode         PracticeMode
  startedAt    DateTime     @default(now())
  endedAt      DateTime?
  totalPoints  Int          @default(0)
  correctCount Int          @default(0)
  wrongCount   Int          @default(0)
  profile      ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  attempts     Attempt[]
  @@index([profileId, startedAt])
}

model Attempt {
  id          String       @id @default(cuid())
  profileId   String
  sessionId   String
  topic       Topic        @default(ARITHMETIC)
  operation   Operation?   // ARITHMETIC
  // Aritmetik alanları
  a           Int?
  b           Int?
  // Saat alanları (gelecek)
  payload     Json?        // örn: {"clockType":"ANALOG","value":"09:45","task":"READ_TIME"}
  difficulty  Difficulty
  response    Int?         // aritmetik cevap
  responseStr String?      // saat/dijital yanıtlar için
  correct     Boolean
  timeMs      Int
  createdAt   DateTime     @default(now())
  session     PracticeSession @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  profile     ChildProfile    @relation(fields: [profileId], references: [id], onDelete: Cascade)
  @@index([profileId, createdAt])
}

model SkillMastery {
  id              String       @id @default(cuid())
  profileId       String
  // skill örn: "ADD", "SUB", "MUL", "DIV", "TIME_READ_ANALOG", "TIME_DIFF"
  skill           String
  level           Int          @default(0)   // 0..10
  rollingAccuracy Float        @default(0)
  rollingAvgMs    Int          @default(0)
  updatedAt       DateTime     @updatedAt
  profile         ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  @@unique([profileId, skill])
}

model Achievement {
  id          String   @id @default(cuid())
  code        String   @unique
  title       String
  description String
  icon        String
  condition   Json
}

model UserAchievement {
  id            String       @id @default(cuid())
  profileId     String
  achievementId String
  awardedAt     DateTime     @default(now())
  profile       ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  achievement   Achievement  @relation(fields: [achievementId], references: [id], onDelete: Cascade)
  @@unique([profileId, achievementId])
}

model DailySummary {
  id             String       @id @default(cuid())
  profileId      String
  date           DateTime     @db.Date
  questionsTotal Int          @default(0)
  correct        Int          @default(0)
  totalPoints    Int          @default(0)
  streakCount    Int          @default(0)
  profile        ChildProfile @relation(fields: [profileId], references: [id], onDelete: Cascade)
  @@unique([profileId, date])
}

model Subscription {
  id               String              @id @default(cuid())
  userId           String
  provider         String              @default("stripe")
  status           SubscriptionStatus  @default(TRIAL)
  planCode         String?             // "PREMIUM_MONTHLY"
  stripeSubId      String?
  stripePriceId    String?
  trialEndsAt      DateTime?
  currentPeriodEnd DateTime?
  createdAt        DateTime            @default(now())
  updatedAt        DateTime            @updatedAt
  user             User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@index([userId, status])
}

model Plan {
  id             String   @id @default(cuid())
  code           String   @unique  // "PREMIUM_MONTHLY"
  stripePriceId  String   @unique
  title          String
  monthlyPriceCents Int
  currency       String   @default("TRY")
  features       Json?
  isActive       Boolean  @default(true)
}


Migrasyon notları (özet):

Attempt tablosuna topic, operation?, payload, responseStr? alanları eklendi.

PracticeSession’a topic, operation?.

Yeni tablolar: SkillMastery, Subscription, Plan.

User.role varsayılanı PARENT yapıldı (faturalandırma akışı için daha doğal).

5) API Sözleşmeleri (Güncellenmiş)

GET /api/question?topic=ARITHMETIC&op=mul&difficulty=easy
Yanıt (örnek):

{ "id": "q1", "topic": "ARITHMETIC", "op": "MUL", "a": 6, "b": 4, "difficulty": "EASY" }


GET /api/question?topic=TIME&task=READ_TIME&type=ANALOG&difficulty=easy (gelecek)
Yanıt (örnek):

{
  "id": "t1",
  "topic": "TIME",
  "task": "READ_TIME",
  "payload": { "clockType": "ANALOG", "imageSeed": "09:45" },
  "difficulty": "EASY"
}


POST /api/attempt (genişletildi)
İstek (aritmetik örneği):

{
  "sessionId": "sess_123",
  "profileId": "p_1",
  "topic": "ARITHMETIC",
  "operation": "DIV",
  "a": 42, "b": 6,
  "difficulty": "MEDIUM",
  "response": 7,
  "timeMs": 4100
}


Yanıt:

{
  "correct": true,
  "pointsAwarded": 12,
  "streak": 5,
  "newBadges": [{ "code": "div_master_30", "title": "Bölme Bilgesi" }],
  "masteryUpdates": [{ "skill": "DIV", "level": 3, "rollingAccuracy": 0.82 }],
  "next": { "suggestedDifficulty": "MEDIUM" }
}


GET /api/subscription/status
Döndürür: status, trialEndsAt, currentPeriodEnd, planCode.

POST /api/billing/checkout → Stripe Checkout URL döndürür.
POST /api/billing/portal → Stripe Customer Portal URL döndürür.
POST /api/stripe/webhook → invoice.paid, customer.subscription.* olayları ile DB günceller.

6) İş Mantığı — Soru Üretimi & Adaptif Motor
6.1 Aritmetik Üretim (güncel)
// lib/generateQuestion.ts (özet mantık)
export function generateArithmetic({ op, difficulty }: { op: "ADD"|"SUB"|"MUL"|"DIV", difficulty: "EASY"|"MEDIUM"|"HARD"|"ADAPTIVE" }) {
  // zorluk bazlı sayı aralıkları
  const ranges = {
    ADD: { EASY:[0,10], MEDIUM:[0,99], HARD:[0,999] },
    SUB: { EASY:[0,20], MEDIUM:[0,99], HARD:[0,999] },
    MUL: { EASY:[1,9],  MEDIUM:[2,12], HARD:[12,99] /* sınırlı */ },
    DIV: { EASY:[1,5],  MEDIUM:[2,9],  HARD:[2,12] }
  };
  // DIV kalansız: q ve d seç → a = q*d, b=d
}


DIV kalansız için: rastgele divisor ve quotient seç; a = divisor * quotient, b = divisor.

MUL için: tablolara uygun aralık.

ADAPTIVE ise mastery verisine göre zorluk dinamik değiştirilir.

6.2 Saat Üretimi (gelecek)

EASY: 5 dakikalık kademeler (örn. 09:45).

MEDIUM: 1 dakikalık kademeler (örn. 07:23).

HARD: 24 saat format dönüşü, süre farkı (örn. 13:45–11:20).

Payload: { clockType: "ANALOG"|"DIGITAL", value: "HH:mm", task: "READ_TIME"|"CONVERT"|"ADD_TIME"|"SUBTRACT_TIME"|"DIFF" }

6.3 Adaptif Motor (beceri-bazlı)

SkillMastery kaydı: skill (ADD/SUB/MUL/DIV/… saat becerileri), level (0–10), rollingAccuracy, rollingAvgMs.

Her attempt sonrası:

EWMA güncellemesi: rollingAccuracy, rollingAvgMs

Level kuralı: Son 20 soruda accuracy ≥ 80% ve avgMs ≤ hedef ise +1; tersi ise −1 (0–10 arası sınırla).

Karışık (MIXED) mod: daha zayıf becerilere daha yüksek örnekleme ağırlığı verilir.

7) Abonelik & Erişim Mantığı

Deneme: Kullanıcı kaydıyla birlikte Subscription.status=TRIAL, trialEndsAt = createdAt + 60 gün.

Geçiş: now() > trialEndsAt ve aktif abonelik yoksa → kilit (sadece 1–2 deneme sorusu + istatistik görüntüleme devre dışı).

Stripe:

Checkout: /api/billing/checkout → fiyat Plan.stripePriceId.

Portal: /api/billing/portal → kart/iptal/plan değişikliği.

Webhook: abonelik durumu güncelleme (ACTIVE/PAST_DUE/CANCELED).

7.1 Route Koruması (örnek kod)
// lib/billing.ts
import { db } from "@/lib/db";
export async function requireActiveOrTrial(userId: string) {
  const sub = await db.subscription.findFirst({ where: { userId }, orderBy: { createdAt: "desc" } });
  const now = new Date();
  if (!sub) return { allowed: false, reason: "no-sub" };
  if (sub.status === "ACTIVE") return { allowed: true };
  if (sub.status === "TRIAL" && sub.trialEndsAt && sub.trialEndsAt > now) return { allowed: true };
  return { allowed: false, reason: sub.status };
}

// app/(practice)/layout.tsx (RSC'ye uygun koruma)
import { requireActiveOrTrial } from "@/lib/billing";
export default async function PracticeLayout({ children }: { children: React.ReactNode }) {
  const user = await getCurrentUser(); // Auth.js
  const gate = await requireActiveOrTrial(user.id);
  if (!gate.allowed) return <UpgradeRequired />; // ödeme yönlendirmesi
  return <>{children}</>;
}

8) UI/UX Güncellemeleri

İşlem seçici: ADD/SUB/MUL/DIV ve Karışık toggle’ları.

Ustalık göstergeleri: Her beceri için “seviye baloncuğu” ve ilerleme çubuğu.

Abonelik banner’ı: Deneme kalan gün sayacı; süre bittiğinde Upgrade çağrısı.

Saat modülü (gelecek): Kadran görseli (SVG/Canvas), dijital ekran; büyük dokunmatik giriş.

9) Akış Şemaları (Flowcharts)
9.1 Abonelik Geçidi
flowchart TD
  A[Sayfa Talebi] --> B[Auth: Kullanıcıyı Al]
  B --> C{Subscription: ACTIVE/TRIAL?}
  C -->|Evet| D[İçeriği Göster]
  C -->|Hayır| E[UpgradeRequired Bileşeni]
  E --> F[Checkout/Portal Butonları]

9.2 Beceri-Bazlı Adaptif (Mixed Mod)
flowchart TD
  A[Attempt Sonucu] --> B[SkillMastery Güncelle]
  B --> C{Zayıf Beceri Var mı?}
  C -->|Evet| D[Zayıf Beceriden Soru Üret]
  C -->|Hayır| E[Seçili veya Rastgele Beceri]
  D --> F[Zorluk = Level'e Göre]
  E --> F
  F --> G[Sonraki Attempt]

9.3 Saat Görevleri (Gelecek)
flowchart TD
  A[Mod Seç: TIME] --> B{Görev}
  B -->|READ_TIME| C[Analog/Dijital Saat Oluştur]
  B -->|CONVERT| D[12/24 Dönüştürme]
  B -->|ADD/SUBTRACT| E[Süre İşlemi]
  B -->|DIFF| F[İki Zaman Arası Fark]
  C --> G[Yanıtı Değerlendir] --> H[Skor/Rozet]
  D --> G
  E --> G
  F --> G

10) Örnek Kod Parçaları (Kritik Noktalar)
10.1 Çarpma/Bölme Soru Üretimi (öz)
// lib/generateQuestion.ts
type Op = "ADD"|"SUB"|"MUL"|"DIV";
export function generateQuestion(op: Op, difficulty: "EASY"|"MEDIUM"|"HARD") {
  const rnd = (min: number, max: number) => Math.floor(Math.random()*(max-min+1))+min;

  if (op === "MUL") {
    if (difficulty === "EASY") return { a: rnd(1,9),  b: rnd(1,9) };
    if (difficulty === "MEDIUM") return { a: rnd(2,12), b: rnd(2,12) };
    return { a: rnd(12,99), b: rnd(2,12) }; // sınırlı 2x2 benzeri
  }

  if (op === "DIV") {
    const divisor = (difficulty==="EASY")? rnd(1,5) : (difficulty==="MEDIUM")? rnd(2,9) : rnd(2,12);
    const quotient = (difficulty==="EASY")? rnd(1,9) : (difficulty==="MEDIUM")? rnd(2,12) : rnd(5,99);
    return { a: divisor*quotient, b: divisor }; // kalansız
  }

  // ADD/SUB (önceki mantık korunur)
  // ...
}

10.2 Abonelik UI—Deneme Sayacı (özet)
// components/TrialBanner.tsx
export function TrialBanner({ daysLeft }: { daysLeft: number }) {
  if (daysLeft <= 0) return null;
  return (
    <div className="rounded-lg border p-3 text-sm flex items-center justify-between">
      <span>Deneme süreniz: {daysLeft} gün kaldı.</span>
      <a href="/settings/billing" className="rounded bg-blue-600 px-3 py-2 text-white">Yükselt</a>
    </div>
  );
}

11) Rozet Kataloğu (Güncel Parça)
Kod	Başlık	Koşul
fifty_total_correct	Azimli Matematikçi	Toplam ≥50 doğru
mul_master_30	Çarpma Şampiyonu	Çarpma ≥30 doğru
div_master_30	Bölme Bilgesi	Bölme ≥30 doğru
tables_5x	Tablo Avcısı	1–5 tablolarında 20/20
mix_wizard_50	Karışık Usta	Karışık modda 50 ardışık doğru
hard_mode_25	Zor’un Efendisi	Zor seviyede ≥25 doğru
accuracy_95	Keskin Nişancı	Oturumda ≥%95 doğruluk (≥20 soru)
(Gelecek) clock_reader_analog	Saat Gözlemcisi	10 kadranlı doğru
(Gelecek) time_math_20	Zaman Ustası	Süre ekleme/çıkarma 20 doğru
12) Güvenlik & Ödeme Uyumluluğu

Veli odaklı ödeme: Billing sayfası yalnız veli oturumunda açılır; çocuk profili PIN ödeme ekranına erişemez.

Webhook imzası (Stripe) doğrulanır; statü DB’ye güvenli yazılır.

KVKK/çocuk verisi: minimum veri, e-posta doğrulama, veri maskeleme.

13) Test Planı (Güncel)

Unit: generateQuestion (MUL/DIV), adaptivity.ts (level up/down), billing.ts (gate).

Integration: /api/attempt → SkillMastery güncelleniyor mu? Rozet tetikleri doğru mu?

Billing: Checkout→webhook→status=ACTIVE akışı; TRIAL bitimi sonrası kısıtlama.

E2E (Playwright): Karışık modda 10 soru → özet; TRIAL bitiş simülasyonu → UpgradeRequired görünümü.

A11y: Saat modülü bileşenleri için ARIA roller (gelecek).

14) Vercel Yayın & Ortam Değişkenleri

DATABASE_URL, NEXTAUTH_SECRET

Stripe: STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, STRIPE_PRICE_PREMIUM_MONTHLY

Vercel Cron: deneme bitişi yaklaşanlara e-posta bildirim (opsiyonel)

15) Roadmap (Revize)

Aşama 1 — Çekirdek+Billing (Şimdi)

MUL/DIV üretimi & değerlendirme

SkillMastery altyapısı (ADD/SUB/MUL/DIV)

Stripe Checkout + Portal + Webhook, 60 gün deneme

Abonelik geçidi (RSC + middleware)

Aşama 2 — Oyunlaştırma & Mixed

Karışık mod, zayıf beceri ağırlıklı seçici

Yeni rozetler (mul/div/mixed) + BadgeToast

Gelişmiş istatistik kartları (beceri ustalık göstergeleri)

Aşama 3 — Adaptif İnce Ayar

Beceri başına hedef süre ve seviye eşikleri

Kişiselleştirilmiş öneriler (örn. “Bugün 7’ler tablosu”)

Aşama 4 — Saat Modülleri (TIME)

Kadranlı/dijital okuma, dönüştürme

Süre ekleme/çıkarma ve fark

Saat rozetleri + istatistikler

Aşama 5 — İyileştirmeler

Sınıf/liderlik kodu (opsiyonel)

PWA ve çevrimdışı kısıtlı çalışma

Velilere haftalık rapor (cron)

16) Kabul Kriterleri (Güncel)

Kullanıcı, MUL/DIV dahil 10+ soru çözer; puan/seri anlık güncellenir.

SkillMastery ilgili beceride güncellenir; Mixed mod zayıf becerilere ağırlık verir.

60 gün boyunca TRIAL erişim; süre bitiminde UpgradeRequired görünür, Checkout çalışır, ACTIVE olunca kısıt kalkar.

(Saat modülü geldiğinde) kadranlı/dijital sorular doğru değerlendirilebilir ve istatistiklere yansır.

İsterseniz…

Prisma migration dosyalarını (yukarıdaki şemaya göre),

Seed script (Plan, Rozetler, örnek mastery),

adaptivity.ts içinde EWMA + level hesaplarının tam kodunu,

api/stripe/webhook örnek handler’ını
hemen üretebilirim.

Şunu dedin:
Harika, kullanıcılar kayıt olurken administrator'un belirlediği listeden okulu ve sınıfını seçebilsin. 
Liderlik tablosu gibi bir sayfa da yapalım (örn: 2. sınıflar ilk 10, kullanıcıların ad ve soyadlarının ilk ikisi görünür gerisi *** ile gösterilir) 
güzel gidiyoruz, Bir Figma instructions oluştur, tasarlamayı düşündüğün şeyi görmek istiyorum.
Spesifikasyonu Oluşturma (Specification Generation):
Onay aldıktan sonra, sağlanan örnek dokümanı bir şablon olarak kullanarak tam spesifikasyonu oluştur. Dokümanın, aşağıdaki bölümleri içermesi zorunludur:
Tasarım Değişkenleri (Design Tokens): Renkler, tipografi, boşluklar (spacing), gölgeler ve kenar yuvarlaklıkları (border radius) için bir sistem oluştur.
Duyarlı Kırılma Noktaları (Responsive Breakpoints): Mobil, tablet ve masaüstü için net ölçüler tanımla.
Bileşen Kütüphanesi (Component Library): Her bir bileşeni; özellikleri (properties), alt bileşenleri (children), varyantları ve durumları (states) ile detaylı olarak tanımla.
Etkileşim Durumları (Interaction States): Hover, active, focus, disabled gibi tüm etkileşim durumlarını tanımla.
Yerleşim Spesifikasyonları (Layout Specifications): Ana yerleşim düzenini ve Z-endeksi hiyerarşisini göster.
Figma Kurulum Talimatları (Figma Setup Instructions): Tasarımcının bu sistemi Figma'da nasıl kuracağına dair net adımlar sun.
ChatGPT:
GPT-5 Pro talebi
Reasoned for 6m 39s

Süper—isteklerinizi (kayıtta okul/sınıf seçimi, liderlik tablosu ve Figma talimatları) doğrultusunda spesifikasyon + Figma instructions dokümanını güncelledim. Aşağıda onay için net ve üretime dönük bir çalışma var. Onaydan sonra, aynı yapıyı temel alarak tam Figma dosyası ve tam teknik spesifikasyon çıktısını oluşturabiliriz.

0) Ürün Güncelleme Özeti

Kayıt (Onboarding): Öğrenci, admin’in tanımladığı listeden “Okul” ve “Sınıf” seçer (serbest metin yok).

Liderlik Tablosu: Örn. “2. sınıflar İlk 10” görünümü. Gizlilik: ad/soyad ilk 2 harf görünsün, kalanı *** ile maskelensin (örn. “Al* Öz***”).

Figma Tasarım Sistemi: Aşağıdaki token’lar, kırılma noktaları, bileşen kütüphanesi, etkileşim durumları, yerleşim ve Z-index ile tam kurulum talimatları.

1) Veri Modeli & Uç Noktalar (güncellemeler)
1.1 Prisma Şema (ekler)
enum Grade { G1 G2 G3 G4 } // ilkokul 1-4

model School {
  id        String        @id @default(cuid())
  name      String
  city      String?
  isActive  Boolean       @default(true)
  classes   Classroom[]
  @@unique([name, city])
}

model Classroom {
  id        String   @id @default(cuid())
  schoolId  String
  code      String   // örn: "2-A", "3-B"
  grade     Grade
  isActive  Boolean  @default(true)
  school    School   @relation(fields: [schoolId], references: [id], onDelete: Cascade)
  @@index([schoolId, grade])
  @@unique([schoolId, code])
}

model ChildProfile {
  // ... mevcut alanlar
  schoolId   String?
  classId    String?
  grade      Int?      // eski alan: dilersen kaldırıp Grade enum'a taşıyabiliriz
  school     School?   @relation(fields: [schoolId], references: [id])
  class      Classroom?@relation(fields: [classId], references: [id])
}


Not: Sınıf seçilince grade, Classroom.grade ile doğrulanır (uyuşmazsa hata). Admin okulları/sınıfları CSV ile içe aktarabilir.

1.2 API Uç Noktaları

GET /api/schools?search=... → {id,name,city}

GET /api/classrooms?schoolId=... → {id,code,grade}

POST /api/admin/schools/import (CSV) – ADMIN rolü

GET /api/leaderboard?grade=G2&range=week&limit=10
Yanıt: { rank, maskedName, schoolName?, points, correctRate, avgMs }[]

Sıralama mantığı (öneri):

Toplam puan (range: gün/hafta/tümü)

Eşitlikte daha düşük ort. süre (avgMs) öne çıkar

Hâlâ eşitse en son doğru cevap zamanı daha yeni olan öne çıkar

Maskleme kuralı: Ad ve Soyad ayrı ayrı: first2 + '***' (daima 3 yıldız).
Örn. “Ali Öztürk” → “Al* Öz*”.

2) Figma Instructions (kurulum ve tasarım yönlendirmesi)

Aşağıdaki adımlar, tasarımcının Figma’da sıfırdan bu sistemi kurmasını sağlar.

2.1 Dosya Yapısı

Pages

00_Foundations (Tokens, Grid, Z-Index, İlke notları)

01_Components (Buton, Input, Select, Tablo, Kart, Rozet vb.)

02_Patterns (Onboarding: Okul/Sınıf; Liderlik; Dashboard; Practice flow)

03_Screens (Gerçek sayfa kompozisyonları)

99_Archive

2.2 Değişkenler (Figma Variables)

Collections

Color / Primitives (grayscale + ana palet)

Color / Semantic (bg, text, primary, success, warning, error)

Type (font family/size/line-height)

Space (4’lük ölçek)

Radius, Shadow, Motion, ZIndex

Modes: Light, Dark (semantic tokenlar iki moda bağlanır)

2.3 Stiller (Styles)

Text Styles: Display/32, H1/28, H2/24, H3/20, Body/16, Caption/12

Color Styles: Semantic token’lardan otomatik türetin (semantic değişkeni stile bağlayın)

Effect Styles: Shadow/1, Shadow/2, Shadow/3

Grid Styles: Container/Sm, Md, Lg (aşağıda)

2.4 Auto Layout Kuralları

Bileşenler: Auto Layout (gap=Space tokens), padding ve corner radius tokenlardan akmalı

Kapsayıcılar: Hug contents yerine genellikle Fill container kullanın

Constraints: Breakpoint frame’lerinde Left & Right pin + Resize davranışları

3) Tasarım Değişkenleri (Design Tokens)

Not: Renkler ve değerler; Figma Variables’da “Primitive” → “Semantic” şeklinde alias yapıda kurulmalıdır.

3.1 Renkler (Light/Dark semantic)

Primitives (örnek HEX):

blue: 50 #EFF6FF, 100 #DBEAFE, 200 #BFDBFE, 500 #3B82F6, 600 #2563EB, 700 #1D4ED8

gray: 50 #F9FAFB, 100 #F3F4F6, 200 #E5E7EB, 400 #9CA3AF, 500 #6B7280, 700 #374151, 900 #111827

green 500 #22C55E; amber 500 #F59E0B; red 500 #EF4444; sky 500 #0EA5E9

Semantic (Light Mode):

color.bg.surface = gray/50

color.bg.elevated = #FFFFFF

color.text.primary = gray/900

color.text.secondary = gray/700

color.border.default = gray/200

color.primary = blue/600

color.success = green/500

color.warning = amber/500

color.error = red/500

color.info = sky/500

Semantic (Dark Mode) örnek:

color.bg.surface = #0B1220

color.bg.elevated = #131A2A

color.text.primary = #E5E7EB

color.text.secondary = #9CA3AF

color.border.default = #1F2937

color.primary = blue/500 (kontrast ayarlı)

3.2 Tipografi

Başlık (çocuk dostu): Nunito veya Baloo 2

Gövde: Inter

Ölçüler (px / line-height):

Display 32 / 40

H1 28 / 36

H2 24 / 32

H3 20 / 28

Body 16 / 24

Caption 12 / 16

Ağırlıklar: Başlık 700, buton 600, gövde 400–500

3.3 Spacing (4’lük ölçek)

space.0=0, 1=4, 2=8, 3=12, 4=16, 5=20, 6=24, 8=32, 10=40, 12=48, 16=64

3.4 Border Radius

radius.sm=6, md=8, lg=12, xl=16, pill=9999

3.5 Shadow (elevation)

shadow.1: y=1, blur=2, α=0.08

shadow.2: y=2, blur=8, α=0.10

shadow.3: y=8, blur=24, α=0.12

3.6 Motion

motion.fast=120ms, normal=200ms, slow=300ms

Easing: standard = cubic-bezier(0.2, 0, 0, 1); emphasized = cubic-bezier(0.3, 0, 0, 1)

3.7 Z-Index (hiyerarşi)

z.base=0, z.header=100, z.dropdown=400, z.sticky=500, z.modal=900, z.toast=1000

4) Duyarlı Kırılma Noktaları (Responsive Breakpoints)

Mobile: ≤ 480 px (tek sütun, 16px yan boşluk)

Tablet: 768 px (2 sütun, 24px yan boşluk)

Desktop: ≥ 1280 px (12 kolon grid, 24px gutter, container max 1200 px)

Grid Styles (Figma):

Container/Sm (Mobile): 1 kol / 16px padding

Container/Md (Tablet): 6 kol / 24px gutter / 24px margin

Container/Lg (Desktop): 12 kol / 24px gutter / 40px margin

5) Bileşen Kütüphanesi (Component Library)

Aşağıda her bileşen için özellikler, alt bileşenler, varyantlar ve durumlar yer alır. Figma’da her biri Auto Layout ile ana bileşen yapın, varyantları Component set olarak tanımlayın.

5.1 Button

Props: size (sm, md, lg), variant (primary, secondary, ghost, danger), icon (none, left, right), fullWidth (bool)

Children: label, optional icon

States: default, hover, active, focus (2px outline color.primary), disabled

Notes: Touch hedefi min. 44×44

5.2 Input (TextField)

Props: label, placeholder, helperText, error (bool), prefixIcon/suffixIcon

States: default, hover, focus, error, disabled

5.3 Select (Okul/Sınıf)

Props: label, placeholder, searchable (true), options (virtual)

Children: trigger, dropdown list, option item

States: default, open, hover/active option, disabled, loading (skeleton)

Variants: SchoolSelect, ClassroomSelect (Classroom listesi schoolId seçimine bağlı)

5.4 Chip (Filter)

Props: type (toggle, single-select), icon?

States: default, selected, hover, disabled

Use: Liderlik sayfasında G1/G2/G3/G4 ve Gün / Hafta / Tümü filtreleri

5.5 Card

Variants: StatCard, ProfileCard, LeaderboardCard

Props: elevation (1,2,3), header, content, actions

5.6 Table (LeaderboardTable)

Props: columns (Rank, Ad/Soyad*, Okul, Puan, Doğruluk, Süre), pagination (yok; top-10), striped

Row States: default, hover, focusable

Row children: LeaderboardRow (aşağıda)

5.7 LeaderboardRow

Props: rank (1–10), maskedName, schoolName?, points, correctRate, avgMs

Variants: top3 (taç/ikon), default

Interaction: Row hover → arkaplan bg.elevated + shadow.1

5.8 Badge (Rozet)

Props: icon, title, code

Variants: earned / locked (opacity 60% + grayscale)

States: hover (tooltip açıklaması)

5.9 Toast / BadgeToast

Props: icon, title, desc, action?

Z-index: z.toast

5.10 ProgressBar & SkillMeter

Props: value, max=100, label?

Variants: SkillMeter → seviye 0–10 bölmeli görünüm

5.11 QuestionCard (Practice)

Props: operation (ADD/SUB/MUL/DIV), a, b, timer?

States: idle, answered-correct, answered-wrong (renk geri bildirimi)

5.12 Avatar (opsiyonel)

Props: initials (maskeli görünümde kullanılmaz), size (24/32/40)

5.13 Modal/Dialog (UpgradeRequired)

Props: title, desc, primaryAction, secondaryAction

States: open/close; focus trap göstergesi

5.14 Pagination (ileride)

Props: page, pageCount, size, disabled

6) Etkileşim Durumları (Interaction States)

Hover: Arkaplan bg.elevated veya alpha artışı; shadow küçük artış (shadow.1)

Active/Pressed: Y’yi 1px bastırılmış hissi, shadow azalt

Focus: 2px dış outline color.primary (WCAG kontrast ≥ 3:1)

Disabled: opacity: 0.5, pointer-events none

Validation: Error durumda border: color.error, yardımcı metin kırmızı

7) Yerleşim Spesifikasyonları (Layout & Z)
7.1 Uygulama İskele

Header (z.header): Logo, kullanıcı menüsü (veli), “Abonelik” butonu

Subheader (ops.): sayfa başlıkları / filtre çubukları

Content: Container grid’e göre

Footer: Basit linkler (KVKK, İletişim)

7.2 Sayfa Örüntüleri

Onboarding (Okul/Sınıf): 2 adım → Adım 1: Okul Select, Adım 2: Sınıf Select (Okula göre filtre) + Devam

Liderlik (Top-10): Üstte Grade Chipleri (G1–G4) + Zaman Filtreleri (Gün/Hafta/Tümü), altında LeaderboardTable

Dashboard: İstatistik kartları + rozetler + kısa yol (Practice başlat)

7.3 Z-Index Hiyerarşisi

header:100, dropdown:400, sticky:500, modal:900, toast:1000

8) Figma Kurulum Talimatları (adım adım)

Variables’ı oluşturun:

Color/Primitives tonlamalarını ekleyin, ardından Color/Semantic koleksiyonunda Light ve Dark Mode’lar oluşturun; semantic değişkenleri primitive’lere alias yapın.

Text Styles: Nunito/Baloo 2 (başlık) ve Inter (gövde) için Text Style setleri açın; değerleri Type variables’a bağlayın.

Space/Radius/Shadow/Motion/ZIndex koleksiyonlarını oluşturup Style’lara bağlayın (örn. Card → radius.lg, shadow.2, padding=space.6).

Grid Styles: Mobile/Tablet/Desktop container gridlerini tanımlayın.

Bileşen Setleri: Button ile başlayın; variant özelliklerini Figma’da Variant properties olarak ekleyin (örn. size=md, variant=primary, state=default).

Token Kullanımı: Her bileşenin fill/border/text değerlerini semantic color variables’a bağlayın (renk değişimi tek noktadan).

Prototyping:

Onboarding akışı (Okul → Sınıf → Tamam),

Liderlik sayfasında Chip seçimleriyle Interactive Components kullanarak durumlar arası geçişler.

Library Yayını: Foundations + Components sayfalarını bir Figma Team Library olarak yayınlayın, ürün dosyalarında Enable edin.

Erişilebilirlik: “Contrast checker” plugin ile metin/zemin kontrastını doğrulayın; odak halkası görünür olmalı.

9) Liderlik Tablosu – Tasarım & Kurallar

Üst Bar:

Başlık: “2. Sınıflar – İlk 10” (Grade chiplerinden seçime göre dinamik)

Filtre Chipleri: G1 G2 G3 G4 (tek seçim), Gün / Hafta / Tümü (tek seçim)

(Ops.) Okul filtresi (admin isterse)

Tablo Sütunları:

Sıra (1–10) – ilk 3’e taç/rozet ikonu

Ad Soyad – maskeli (“Al*** Öz***”)

Okul – (opsiyonel görünür)

Puan

Doğruluk (%, 0–100)

Ort. Süre (sn)

Mask Adımı (UI metin kuralı):

Her ad parçasında (ad/soyad): slice(0,2) + '***'

Örnek: “Çağla Kılıç” → “Ça* Kı*”

Tek parça adlar: “Ali” → “Al*”

Boş/eksik soyad varsa sadece adı göster.

Bilgilendirme: Üst altta küçük not: “Gizlilik için ad/soyad maskelenmiştir.”

10) Onboarding (Okul & Sınıf) – Tasarım & Akış

Adım 1:

Başlık: “Okulunu Seç”

SchoolSelect (searchable), yükleme durumunda skeleton

Adım 2:

Başlık: “Sınıfını Seç”

ClassroomSelect – yalnız seçilen okula ait sınıflar

Devam → profil kaydında schoolId, classId zorunlu kaydedilir

Hata Durumları:

Okul seçili değilse Sınıf kapalı (disabled)

Sınıf grade’i, profil grade’i ile uyumsuzsa modal uyarı + düzeltme çağrısı

11) Teknik Notlar (gizlilik & performans)

PII azaltma: Liderlikte yalnız maskeli ad + okul adı (opsiyonel).

Sorgu: Haftalık liderlik için Attempt → PracticeSession üzerinden SUM(points) + AVG(timeMs) (tarih aralığı filtreli).

Ön-hesaplama (ops.): Gece cron ile haftalık/günlük skor tablolarını materialize edin (performans).

Test: Mask fonksiyonu TR karakterleri (ç, ğ, ı, ö, ş, ü) ile test edilir.

Mask Pseudo (kod mantığı):

function maskPart(s: string) {
  if (!s) return "";
  const two = [...s].slice(0,2).join(""); // Unicode güvenli
  return two + "***";
}

function maskFullName(name: string) {
  const parts = name.trim().split(/\s+/);
  if (parts.length === 1) return maskPart(parts[0]);
  return `${maskPart(parts[0])} ${maskPart(parts[parts.length-1])}`;
}

12) Sayfa Dökümü (Next.js App Router)
app/
  onboarding/school/page.tsx
  onboarding/class/page.tsx
  leaderboard/page.tsx            // ?grade=G2&range=week
  admin/schools/page.tsx          // CSV içe aktar
  admin/classes/page.tsx


Leaderboard UI Props: grade, range (day|week|all), schoolId?

SSR/RSC: Filtreler URL param’larına bağlı, tablo Server Component ile veri çeker.

13) Tam Spesifikasyon Şablonu (Onaydan sonra %100 doküman)

Aşağıdaki bölümler, şimdi sunduğum içeriğin genişletilmiş ve “tam spesifikasyon” formudur:

Tasarım Değişkenleri (Design Tokens) – (renk, tipografi, spacing, shadow, radius, motion, z-index tabloları + kullanım kuralları)

Duyarlı Kırılma Noktaları – grid detayları, container genişlikleri, bileşen yeniden akış kuralları

Bileşen Kütüphanesi – her bileşenin props/children/variants/states tablo formatında; örnek görseller

Etkileşim Durumları – tüm durumların renk/outline/motion detayları

Yerleşim Spesifikasyonları – App Shell, sayfa şablonları, grid & spacing kuralları, Z-index diyagramı

Figma Kurulum Talimatları – adım adım değişkenler, stiller, component setleri, prototip bağlantıları

Onboarding Akışı – Okul/Sınıf ekranları (boş/loader/başarılı/hata)

Liderlik Tablosu – filtre, tablo, mask kuralı, sıralama ilkeleri

Erişilebilirlik & Lokalizasyon – kontrast, odak, TR karakter desteği

Ekler – CSV şeması (school/class), API sözleşmeleri, test planı, örnek veriler

Onay için Son Kontrol Listesi

 Okul/Sınıf seçimi liste kontrollü ve onboarding’de iki adım mı?

 Liderlik tablosu 2. sınıflar ilk 10 gibi filtrelerle çalışıyor ve ad/soyad maskeleniyor mu?

 Figma’da Design Tokens ve Component Library yapılarını bu talimata göre kuralım mı?

Hazırsanız, bu talimatları birebir uygulayarak Figma temel dosyasını çıkarırım; ardından tam spesifikasyon dokümanını (tablolar ve görsellerle) teslim ederim.

Şunu dedin:
Gayet güzel, simaülatif bir giriş sayfası login sayfası tasarlayabilir miyiz, görmek istiyorum
ChatGPT:
GPT-5 Pro talebi
Reasoned for 6m 10s

Hazır! Aşağıdaki etkileşimli mockup dosyasıyla “Veli Girişi / Öğrenci (PIN)” tab’lı, karanlık modlu ve PIN tuş takımlı simülatif login sayfasını görebilirsiniz:

Login Sayfası Mockup’ı İndir & Aç

Dosyayı açınca:

Üstte Karanlık Mod düğmesi var.

Veli Girişi sekmesinde e‑posta/şifre alanları, “şifreyi göster” ikonu ve basit doğrulama.

Öğrenci (PIN) sekmesinde 4 haneli PIN noktaları ve tuş takımı (Sil/⌫ dahil).

Başarılı/hatali girişte Toast bildirimleri çıkar.

Tasarım değişkenleri (renk/spacing/shadow/radius) ve responsive kurallar, önceki Design Tokens ile uyumlu.

Neler içeriyor? (Öne çıkanlar)

Design Tokens (CSS Değişkenleri)
Renkler, gölgeler, radius, spacing ve motion süreleri :root altında tanımlı. dark sınıfı ile karanlık mod aynı token’larla çalışıyor.

Bileşenler

Tabs (Veli / Öğrenci) – role="tablist" erişilebilir.

TextField – focus halinde outline + gölge; hata mesajı örneği.

Password toggle – göz ikonuyla göster/gizle.

PIN Pad – 3×4 grid, 4 haneye kadar giriş, dolan dot göstergeleri.

Buttons – birincil / ikincil varyant, hover/active/disabled durumları.

Toast – başarı/hata/info renkleri.

Duyarlı Yerleşim
Mobilde tek sütun, ≥900px’de sol tarafta illüstrasyon, sağda form paneli; panel max genişliği ~420px.

Erişilebilirlik
Etiketler, aria-* öznitelikleri, klavye etkileşimine uygun odak halkaları, kontrastlı renkler.

Next.js (App Router) + Tailwind için TSX örneği (isteğe bağlı)

Aynı görünümü projeye taşımak için, Tailwind kullandığınızı varsayarak bir iskelet:

// app/(marketing)/login/page.tsx
import Link from "next/link";

export default function LoginPage() {
  return (
    <main className="min-h-screen bg-gradient-to-b from-gray-50 to-gray-50/60">
      <header className="sticky top-0 z-50 flex items-center justify-between px-6 py-4">
        <div className="flex items-center gap-3 font-extrabold">
          <div className="h-9 w-9 rounded-xl bg-gradient-to-br from-sky-300 to-blue-600 grid place-items-center text-white">M</div>
          <span>Matematik Pratik</span>
        </div>
        {/* Dark mode toggle burada theme provider'a bağlanır */}
      </header>

      <section className="mx-auto grid max-w-6xl grid-cols-1 gap-6 px-4 pb-24 pt-10 md:px-6 lg:grid-cols-2">
        <div className="rounded-2xl border bg-white p-8 shadow-2xl/20 dark:border-gray-800 dark:bg-gray-900">
          {/* SVG illüstrasyon (mockup dosyasındaki ile aynı) */}
          <div className="aspect-[3/2] rounded-xl bg-gradient-to-br from-blue-100 to-blue-200" />
        </div>

        <aside className="rounded-2xl border bg-white p-8 shadow-2xl/20 dark:border-gray-800 dark:bg-gray-900">
          <h1 className="font-extrabold text-2xl md:text-3xl">Tekrar hoş geldin! 👋</h1>
          <p className="mt-2 text-gray-600 dark:text-gray-300">Hesabınla devam et ya da öğrenciler için PIN ile giriş yap.</p>

          {/* Tabs */}
          <div className="mt-6 inline-grid grid-flow-col gap-2 rounded-full border bg-gray-50 p-1 dark:border-gray-800 dark:bg-gray-800">
            {/* Tab buttons - state yönetimini client komponentinde yapın */}
            <button className="rounded-full px-4 py-2 font-semibold text-white bg-blue-600 shadow-md">Veli Girişi</button>
            <button className="rounded-full px-4 py-2 font-semibold text-gray-700 dark:text-gray-200">Öğrenci (PIN)</button>
          </div>

          {/* Form alanları - client state ile iki form arasında geçin */}
          <form className="mt-6 grid max-w-md gap-4">
            <div>
              <label className="mb-1 block text-sm font-semibold">E‑posta</label>
              <div className="flex items-center gap-2 rounded-xl border bg-gray-50 px-3 py-3 focus-within:border-blue-500 focus-within:ring-4 focus-within:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800">
                <input type="email" placeholder="ornek@posta.com" className="w-full bg-transparent outline-none" />
              </div>
            </div>
            <div>
              <div className="mb-1 flex items-baseline justify-between">
                <label className="block text-sm font-semibold">Şifre</label>
                <Link href="#" className="text-sm text-gray-500 hover:underline">Şifremi unuttum</Link>
              </div>
              <div className="flex items-center gap-2 rounded-xl border bg-gray-50 px-3 py-3 focus-within:border-blue-500 focus-within:ring-4 focus-within:ring-blue-500/20 dark:border-gray-700 dark:bg-gray-800">
                <input type="password" placeholder="••••••••" className="w-full bg-transparent outline-none" />
                {/* Şifre göster butonu client side */}
              </div>
            </div>
            <button className="mt-2 inline-flex w-full items-center justify-center gap-2 rounded-xl bg-blue-600 px-4 py-3 font-bold text-white shadow-md hover:-translate-y-0.5 active:translate-y-0 transition">Giriş Yap</button>
            <div className="grid grid-cols-[1fr_auto_1fr] items-center gap-4 text-xs text-gray-500">
              <span className="h-px bg-gray-200 dark:bg-gray-700" />
              <span>ya da</span>
              <span className="h-px bg-gray-200 dark:bg-gray-700" />
            </div>
            <button type="button" className="inline-flex w-full items-center justify-center gap-2 rounded-xl border bg-gray-50 px-4 py-3 font-semibold dark:border-gray-700 dark:bg-gray-800">
              Google ile devam et
            </button>
            <p className="text-center text-xs text-gray-500">Hesabın yok mu? <Link href="#" className="underline">Kayıt ol</Link></p>
          </form>
        </aside>
      </section>

      <footer className="px-6 py-10 text-center text-xs text-gray-500">© 2025 Matematik Pratik</footer>
    </main>
  );
}


Bu TSX iskeleti; App Router’da çalışır. PIN tuş takımı, tabs state, şifre göster gibi etkileşimler için bir client komponenti ("use client") ekleyip mockup’taki JS’i React state’ine uyarlayabilirsiniz.

Bir sonraki adım?

Mockup’ta görmek istediğiniz bir düzen/detay varsa (ör. Okul/Sınıf seçimine hızlı geçiş, deneme süresi sayacı, SSO buton çeşitleri) söyleyin; dosyayı aynı linkten güncellerim.

İsterseniz aynı stil ile Onboarding (Okul/Sınıf) ve Liderlik Top-10 ekranlarını da indirilebilir prototip olarak hazırlayabilirim.
