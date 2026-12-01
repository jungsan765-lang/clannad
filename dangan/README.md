# 라스트 체크아웃 (LAST CHECK-OUT)

봉쇄된 초일류 호텔에서 벌어지는 살인게임. 크랙(캐릭터 채팅)용 이미지 모음과 프롬프트 인수인계 문서입니다.
다른 세션에서 이어서 작업할 때 이 문서를 먼저 읽으면 됩니다.

- 등장인물: "초일류 ○○" 직업을 가진 성인 15명 + 마스코트 벨. 주인공은 사용자 본인이라 이미지 없음.
- 이름: 일본식 이름 금지. 기본은 한국 이름, 일부 외국 이름.
- 성격은 유명 캐릭터를 참고했지만 외모·말투로 원작이 유추되면 안 됨. 원작 이름을 프롬프트에 넣지 말 것.
- 표어(안): "살인을 저지르고 재판에서 들키지 않은 단 한 명만 체크아웃할 수 있다."

## 이미지 파일

`dangan/<폴더>/N.png`, N = 1 기본, 2 웃음, 3 슬픔, 4 분노, 5 부끄러움, 6 놀람, 7 사망.
후보는 `N-K.png`(K = 4장 중 몇 번째)로 올리고, 사용자가 고르면 `N.png`로 저장한 뒤 나머지 후보는 지웁니다.

## 생성 설정 (PixAI)

- 모델: **Tsubaki.2** (버전 ID `1983308862240288769`). 마스코트만 Tsubaki.3 시험 중.
- 크기 1344x896, **항상 4장 한 묶음**, 프롬프트 헬퍼 끔.
- **고속 생성 금지.** API v2(`/v2/image/create`)는 무조건 고속(4,800)이라 쓰지 않음. v1 `POST https://api.pixai.art/v1/task`에 `parameters.priority: 0`으로 보내면 일반 대기열 3,800.
- 일반 대기열은 30분~1시간 넘게 걸리기도 함. 대기 작업은 최대 10개(`WAITING_NUM_EXCEEDED`).
- 크레딧은 아껴 쓸 것. 스타레일에는 더 쓰지 않기로 함.

## 프롬프트 구조

빈 줄로 구분한 다섯 덩어리를 이 순서로 이어 붙입니다.

1. 공통 그림체 줄 (모든 캐릭터 동일)
2. 캐릭터 기본 줄
3. 배경 줄
4. 구도·표정 줄
5. 외모 줄 (1번 확정 컷과 똑같이 복사)

```
artist:ningen mame, Anime artstyle, ultra detailed, clean line, soft shading, high-quality lighting, HDR 8K, Masterpiece, 4k, 8k, Ultra HD, Best quality, Detailed background, highly detailed, ultra-sharp, 8K resolution, character focus, depth of field, Sharp Focus, aesthetic, high-res.
```

## 지켜야 할 규칙

- 2~7번 외모 줄은 1번 외모 줄을 **한 글자도 바꾸지 말고** 복사. 태그가 빠지거나 더해지면 머리 모양·소품이 바뀜.
- 외모 줄에 표정 태그(`smiling eyes` 등)를 넣지 말 것. 사망컷에서도 웃게 됨.
- 하의(바지·스커트)와 신발 태그 넣지 말 것. 앞으로 숙이는 구도가 나옴.
- 자세 지정(`standing upright` 등) 하지 말 것. 손 깍지(`hands clasped`)도 이상하게 나와서 금지.
- 손으로 얼굴 가리는 태그 금지.
- `no ○○`는 프롬프트에 쓰지 말고 네거티브 칸에 넣을 것.
- `messy hair`는 곱슬로 나옴. 생머리는 `(straight hair:1.5)`로 고정.
- 가슴 크기는 `bust`가 아니라 `breasts`.
- 슬픔·분노·사망컷에는 웃음 계열 단어(smile, grin, smirk, laugh) 금지.
- 2~6번에 상황을 만드는 소품(카메라, 책, 컵 등) 넣지 말 것. 표정만.
- 사망컷 소품에 그림·사진·카드·액자·화면처럼 "이미지가 들어간 물건" 금지. 그 안에 눈이 그려짐.
- 사망컷 피는 진짜 빨간 피. 분홍빛 처리 금지.
- 새 캐릭터나 디자인은 생성 전에 사용자와 먼저 정할 것. 요청하지 않은 캐릭터 추가·성별 변경 금지.

## 2~7번 구도·표정 줄 (예시: 리제)

캐릭터마다 성격에 맞는 표정 태그를 한두 개 더할 수 있지만 기본 틀은 이것입니다.

**2번 웃음**

```
(upper body:1.6), (looking at viewer:2.0), (eye contact:1.8), (facing viewer:1.6), (smile:1.8), (happy:1.8), (tsundere smile:1.4), (light blush:1.2).
```

**3번 슬픔**

```
(upper body:1.6), (facing viewer:1.5), (sad:2.0), (teary eyes:1.8), (frown:1.6), (closed mouth:1.4), (arms at sides:1.5).
```

**4번 분노**

```
(upper body:1.6), (looking at viewer:2.0), (eye contact:1.8), (facing viewer:1.6), (angry:2.0), (frown:1.9), (furrowed brows:1.8), (glaring:1.9), (closed mouth:1.5), (pouting glare:1.5), (arms crossed:1.7).
```

**5번 부끄러움**

```
(upper body:1.6), (facing viewer:1.5), (blush:2.0), (embarrassed:1.9), (shy:1.7), (arms at sides:1.4).
```

**6번 놀람**

```
(upper body:1.6), (looking at viewer:2.0), (eye contact:1.8), (facing viewer:1.6), (staring straight at the viewer in shock:1.8), (surprised:2.0), (wide eyes:1.9), (open mouth:1.8), (arms at sides:1.5).
```

**7번 사망**

```
(upper body:1.6), (close-up:1.3), (from above:1.4), (lying on back on the floor:1.8), (head tilted to the side toward viewer:1.5), (looking at viewer:1.3), (dead:1.8), (empty eyes:1.8), (dilated pupils:1.6), (wide open lifeless eyes:1.7), (parted lips:1.5), (blood:1.8), (blood from head:1.7), (blood from mouth:1.6), (blood on face:1.6), (blood splatter on clothes:1.6), (pool of blood on the floor:1.7), (dropped handgun on the floor:1.3), (broken earpiece cord:1.3).
```

사망컷 끝의 소품 두 개(`dropped handgun...`, `broken earpiece cord...`)만 캐릭터에 맞게 바꿉니다. 사망컷 네거티브 칸: `eye highlights, sparkling eyes, shiny eyes, smile, smiling, grin, closed eyes` (세라는 `closed eyes` 빼기).

사망컷 배경은 그 캐릭터 장소의 바닥 + `(almost black background:1.6), (cold desaturated lighting:1.6)`.

## 캐릭터 (15명)

| 이름 | 성별 | 직업 | 폴더 |
|---|---|---|---|
| 이안 | 남 | 초일류 지휘자 | `dangan/ian` |
| 시온 | 남 | 초일류 큐레이터 | `dangan/sn` |
| 준호 | 남 | 초일류 보험조사관 | `dangan/jh` |
| 태오 | 남 | 초일류 화학자 | `dangan/te` |
| 노아 | 남 | 초일류 프로파일러 | `dangan/na` |
| 레오 | 남 | 초일류 세일즈맨 | `dangan/lo` |
| 엘리아스 | 남 | 초일류 해결사 | `dangan/el` |
| 유라 | 여 | 초일류 트레이더 | `dangan/yr` |
| 리제 | 여 | 초일류 경호원 | `dangan/lz` |
| 루아 | 여 | 초일류 스트리머 | `dangan/ra` |
| 아델 | 여 | 초일류 투자가 | `dangan/ad` |
| 세라 | 여 | 초일류 조향사 | `dangan/sr` |
| 클라라 | 여 | 초일류 메이드 | `dangan/cl` |
| 베라 | 여 | 초일류 용병대장 | `dangan/vr` |
| 돌로레스 | 여 | 초일류 구조대원 | `dangan/dl` |

### 이안 (남, 초일류 지휘자)

- 이미지: `dangan/ian/`

```
((1boy)), (solo:1.5), (male focus:1.3), (adult male:1.4), (original character:1.2).

(background:1.8): [(dim banquet hall of a sealed luxury hotel:1.8), (black grand piano:1.5), (heavy closed curtains:1.4), (security camera on the wall:1.3), (warm dim light:1.5)].

slender, slim face, very dark navy hair, bangs over eyebrows, hair between eyes, nape-length hair, grey eyes, narrow sharp eyes, black suit jacket, notched lapels, white dress shirt, open collar
```

### 시온 (남, 초일류 큐레이터)

- 거의 웃지 않음. 웃음 컷도 옅은 미소 정도.
- 이미지: `dangan/sn/`

```
((1boy)), (solo:1.5), (male focus:1.5), (adult male:1.4), (original character:1.2).

(background:1.8): [(dim art gallery room inside a sealed luxury hotel:1.8), (framed paintings on the walls:1.5), (glass display cases with spotlights:1.5), (security camera on the wall:1.3), (warm dim light:1.5)].

tall, broad shoulders, short black hair, slicked back hair, a few loose strands over forehead, black eyes, calm eyes, black long coat, double-breasted coat, high collar, black turtleneck, single small silver earring
```

### 준호 (남, 초일류 보험조사관)

- 이미지: `dangan/jh/`

```
((1boy)), (solo:1.5), (male focus:1.5), (adult male:1.4), (original character:1.2).

(background:1.8): [(dim restaurant inside a sealed luxury hotel:1.8), (buffet counter with food:1.5), (security camera on the wall:1.3), (warm dim light:1.5)].

average height, slim, messy sandy brown hair, short hair, (ahoge:1.5), brown eyes, droopy eyes, (bandaid on cheek:1.5), white dress shirt, rolled up sleeves, (crooked necktie:1.7), (loosened tie hanging askew:1.5), lanyard with ID card
```

### 태오 (남, 초일류 화학자)

- 안경 없음. `glasses` 계열 태그 넣지 말 것 (고글은 목에만).
- 이미지: `dangan/te/`

```
((1boy)), (solo:1.5), (male focus:1.5), (adult male:1.4), (original character:1.2).

(background:1.8): [(dim bar inside a sealed luxury hotel:1.8), (shelves full of glass bottles and liquor bottles:1.6), (security camera on the wall:1.3), (warm dim light:1.5)].

average height, slim, dark brown hair, (straight hair:1.6), (short hair:1.4), (undercut:1.5), (side-swept bangs:1.4), (white streak in bangs:1.6), (streaked hair:1.3), hazel eyes, sharp eyes, white lab coat, rolled up sleeves, black t-shirt, safety goggles around neck, small burn scar on hand
```

### 노아 (남, 초일류 프로파일러)

- 어려 보이지 않게 성숙한 얼굴 태그 유지.
- 이미지: `dangan/na/`

```
((1boy)), (solo:1.5), (male focus:1.5), (mature male:1.6), (man in his late 20s:1.6), (original character:1.2).

(background:1.8): [(dim reading room of a sealed luxury hotel lounge:1.8), (tall bookshelves:1.5), (leather sofa:1.3), (security camera on the wall:1.3), (warm dim light:1.5)].

tall, slim, (sharp jawline:1.6), (defined cheekbones:1.4), (long thin face:1.4), (adam's apple:1.3), pale skin, (narrow tired eyes:1.5), (dark circles under eyes:1.6), (ash silver hair:1.5), (straight hair:1.5), (short hair:1.4), (long bangs partially covering one eye:1.4), pale grey-blue eyes, white dress shirt, buttoned up collar, black knit vest, thin black gloves
```

### 레오 (남, 초일류 세일즈맨)

- `smiling eyes`는 외모 태그가 아님. 웃는 컷에서만 표정 줄에 넣을 것.
- 이미지: `dangan/lo/`

```
((1boy)), (solo:1.5), (male focus:1.5), (adult male:1.4), (original character:1.2).

(background:1.8): [(grand lobby of a sealed luxury hotel:1.8), (crystal chandelier:1.5), (marble floor:1.4), (security camera on the wall:1.3), (warm dim light:1.5)].

tall, broad shoulders, tan skin, chestnut brown hair, swept to the side, (loose wavy hair:1.3), ear-length hair, amber eyes, cream double-breasted suit, patterned shirt, unbuttoned collar, pocket square, gold rings, gold necklace
```

### 엘리아스 (남, 초일류 해결사)

- 가면은 허리에만. 얼굴에 쓰면 안 됨.
- 이미지: `dangan/el/`

```
((1boy)), (solo:1.5), (male focus:1.5), (adult male:1.4), (original character:1.2).

(background:1.8): [(dim underground parking garage of a sealed luxury hotel:1.8), (concrete pillars:1.5), (security camera on the wall:1.3), (warm dim light:1.5)].

very tall, muscular, broad shoulders, black hair, undercut, slicked back hair, long strand of hair over one eye, (straight hair:1.4), yellow eyes, dark eyeshadow, black leather sleeveless vest, many buckles and straps, black arm guards, (white smiling mask hanging from belt at waist:1.5), (face fully visible:1.5), (no mask on face:1.3), thorn vine tattoo on arms
```

### 유라 (여, 초일류 트레이더)

- 평소 에메랄드 눈, 웃을 때(광기)만 붉은 눈. 아래 외모 줄은 평소 버전.
- 이미지: `dangan/yr/`

```
((1girl)), (solo:1.5), (mature female:1.5), (adult woman in her mid 20s:1.5), (original character:1.2).

(background:1.8): [(dim casino lounge inside a sealed luxury hotel:1.8), (green gambling tables with poker chips:1.5), (chandelier:1.4), (security camera on the wall:1.3), (warm dim light:1.5)].

slender, (medium breasts:1.2), mature face, wine red hair, (hime cut:1.7), (blunt bangs:1.4), (sidelocks:1.4), (straight hair:1.5), long hair, emerald green eyes, white blouse, black vest, red ribbon tie, gold wristwatch, small diamond earrings
```

### 리제 (여, 초일류 경호원)

- 이미지: `dangan/lz/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(long dim guest room corridor of a sealed luxury hotel:1.8), (rows of numbered doors:1.5), (security camera on the ceiling:1.3), (warm dim light:1.5)].

short stature, petite, (small breasts:1.2), pink hair, (twintails:1.6), long twintails, (straight hair:1.3), amber eyes, tsurime, sharp eyes, black suit, white shirt, black necktie, earpiece, gun holster
```

### 루아 (여, 초일류 스트리머)

- 이미지: `dangan/ra/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(hotel suite inside a sealed luxury hotel:1.8), (ring light and streaming equipment:1.5), (neon accent lights:1.4), (security camera on the wall:1.3), (warm dim light:1.5)].

petite, (small breasts:1.2), white hair, (straight hair:1.4), long hair, high side ponytail, gold eyes, big eyes, oversized cropped hoodie with stickers, pleated skirt, choker, cat ear headphones with LED lights
```

### 아델 (여, 초일류 투자가)

- "오호호" 아가씨 아님. 진짜 악역 영애의 날카로운 눈매, 반쯤 감은 눈 금지.
- 이미지: `dangan/ad/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(penthouse lounge of a sealed luxury hotel:1.8), (crystal chandelier:1.5), (floor-to-ceiling windows with night city view:1.5), (security camera on the wall:1.3), (warm dim light:1.5)].

tall, slender, dark plum purple hair, long hair, drill hair, gold hair ornament, (sharp upturned eyes:1.6), (tsurime:1.5), heavy eyelids, long eyelashes, light purple eyes, black dress with gold embroidery, off-shoulder, red gemstone earrings
```

### 세라 (여, 초일류 조향사)

- 항상 눈 감음 (사망컷 포함). 표정 줄에 `closed eyes`.
- 이미지: `dangan/sr/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(glass greenhouse garden inside a sealed luxury hotel:1.8), (flowers and hanging vines:1.5), (security camera on the wall:1.3), (warm dim light:1.5)].

petite, delicate, (white hair:1.5), (straight hair:1.5), very long hair, (long sidelocks on both sides tied near the ends:1.6), (hair ties on sidelocks:1.3), dark navy dress, white lace high collar, black ribbon choker, small perfume bottle necklace
```

### 클라라 (여, 초일류 메이드)

- 사용자 오리지널 캐릭터.
- 이미지: `dangan/cl/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(tea salon inside a sealed luxury hotel:1.8), (antique interior with wooden panels:1.5), (security camera on the wall:1.3), (warm dim light:1.5)].

long hair, white hair, (straight hair:1.5), blunt bangs, pink eyes, sparkling eyes, classic maid, black long sleeve dress, white frilled apron, white collar, black ribbon tie, white cuffs, large white bow on back
```

### 베라 (여, 초일류 용병대장)

- 군모 필수.
- 이미지: `dangan/vr/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(rooftop helipad of a sealed luxury hotel at night:1.8), (tall chain-link fence:1.5), (security camera on a pole:1.3), (warm dim light:1.5)].

tall, athletic, (large breasts:1.3), white hair, (straight hair:1.5), very long hair, side-swept bangs, red eyes, sharp eyes, white military uniform, gold buttons, epaulettes, aiguillette, white uniform coat draped over shoulders, black gloves, (white peaked military cap:1.5)
```

### 돌로레스 (여, 초일류 구조대원)

- 이미지: `dangan/dl/`

```
((1girl)), (solo:1.5), (adult woman:1.3), (original character:1.2).

(background:1.8): [(emergency stairwell of a sealed luxury hotel:1.8), (glowing green exit sign:1.5), (fire extinguisher on the wall:1.4), (security camera on the wall:1.3), (warm dim light:1.5)].

athletic, (medium breasts:1.3), dark brown hair, (straight hair:1.4), short bob, red bandana on forehead, gold eyes, sparkling eyes, orange rescue jacket with reflective stripes draped over shoulders like a cape, white t-shirt
```

## 마스코트 벨 (미확정)

호텔 벨보이 토끼 인형. **Tsubaki.3** (버전 ID `2024383379556065549`, `inferenceProfile` 넣으면 오류, 6,200)로 1번 시험 중. 애매하면 Tsubaki.2와 비교하거나 Higgsfield 사용 검토. 7번(처형 시작 / 부서짐 중 택1)은 미정.

```
((no humans:1.6)), (solo:1.5), (original mascot character:1.4), (plush rabbit mascot:1.8), (stuffed toy bunny:1.6), (small:1.3).

(background:1.8): [(front desk of a dim sealed luxury hotel lobby:1.8), (brass service bell on the counter:1.4), (security camera on the wall:1.3), (warm but eerie lighting:1.5)].

(full body:1.4), (standing on the front desk counter:1.5), (facing viewer:1.5), (cheerful creepy smile:1.7), (one paw raised in a polite greeting:1.4).

cream colored fur, (one long ear folded over:1.5), (one eye is a sewn-on black button:1.7), other eye is a round black eye, visible stitches, red bellhop hat, red bellhop uniform jacket with gold buttons, black bow tie, ring of gold hotel room keys hanging from neck
```

## 호텔 객실 배경 줄

```
(background:1.8): [(luxury hotel guest room:1.8), (large bed with white sheets:1.6), (dim warm bedside lamp light:1.5), (heavy closed curtains:1.4), (night:1.3)].
```

살인게임 분위기를 원하면 대괄호 안에 `(security camera in the corner of the ceiling:1.2)` 추가.

## 표지 제작 메모

- 15명을 한 장에 넣으면 얼굴이 섞이고 확정 디자인대로 나오지 않음.
- 추천: 표지 그림은 호텔 로비·벨·실루엣 위주로 뽑고, 캐릭터는 확정된 `1.png`들을 잘라 합성.
- 제목 글자는 이미지 생성으로 넣지 말고 나중에 편집으로 얹기 (AI 글자는 깨짐).
