# ¹⁵¹Eu の蒸発冷却 — 理論と、我々がどこまで言えるか

> **このページは「BEC を作るまで」を扱う。** できた凝縮体で何をするか（EdH、flower、
> スピノル相図）は別の話で、[実験のためのシミュレーション](Overview) と
> [確定した事実](Established-Results) にある。
>
> 前提知識は仮定しない。理論は文献に遡って書き、我々の計算結果は必ず出典・確信度・
> 検証型つきで書く。**この 2 つを段落の中で混ぜない。**

最終改訂 **2026-08-22**。

---

## 0. 読み方

**確信度**（[確定した事実](Established-Results) と同じ語彙）:

| 階層 | 意味 |
|---|---|
| **proven** | 解析的な恒等式、または丸め誤差の範囲での一致 |
| **measured** | 独立な計算との数値的一致。許容誤差を明記する |
| **indicated** | 計算 1 本のみ。独立チェック無し |
| **assumed** | モデルまたは文献から継承。ここでは検証していない |
| **撤回** | 報告されたが誤り。同じ数字が復活しないよう機構ごと残す |

**検証型**（確信度と直交する軸。混ぜてはならない）:
**A** = コードの正しさ、**B** = 物理の一致（閉形式・極限・対称性）、
**C** = 公表された**実験**データとの一致。

**このページは撤回の権威ではない。** 各主張の status はリポジトリ側の台帳
`docs/campaign/claims.toml`（`eu-evap-*` の 11 行）がフィールドとして持っており、
CI のゲートが「撤回された値が使用箇所で無標のまま書かれていないか」を検査している。
このページと台帳が食い違ったら**台帳が正しく、このページが古い**。

**この記事の一行要約。**

> **euv3 のランプは熱力学的に 4.41×10⁴ 個の凝縮を許す（実測 5.02×10⁴ の 88 %）。
> 最適化とは「ランプを最後まで走らせないこと」であり、ランプを半分にすると的は
> +36 % 動く。だが古典場はそこに到達しない — 3 seed で 0.05σ、律速は熱力学の
> 的ではなく場の側にある。**

以下はその主張がどこから来て、どこで止まっているかの全体像である。

---

## 1. 何を作ろうとしているのか

上妻研は 2022 年に ¹⁵¹Eu の BEC を報告した（[Miyazawa, Inoue, Matsui, Nomura, Kozuma,
PRL **129**, 223401 (2022)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.129.223401)、
[arXiv:2207.11692](https://arxiv.org/abs/2207.11692)）。交差光双極子トラップ（FORT）中の
強制蒸発で、

| | 値 |
|---|---|
| 蒸発開始 | N = 3.5×10⁶、T = 50 µK、深さ 350 µK（10 W、H ビームのみ） |
| BEC 開始点 | N = 1.61×10⁵、T = 349 nK、(97, 226, 217) Hz |
| 終端 | **N₀ = 5.02×10⁴**、ほぼ純粋な BEC |
| 散乱長 | **a_s = 110(4) a_B** |
| Feshbach | 1.32 G に共鳴、幅 10 mG |

Eu は [Xe]4f⁷6s² ⁸S₇/₂ という**軌道角運動量ゼロ**の強磁性原子で、μ ≈ 6.98 µ_B、
ε_dd ≈ 0.55。Dy/Er と違って基底状態が球対称なので、双極子相互作用がスピン依存接触相互
作用より強い（c_dd/c₁ ≈ 47）という他にない領域に入る。

**問題設定（issue #75）**: このランプを最適化して、より多く・より冷たい凝縮体を作る
スケジュールを実験室に渡す。同時に、まだ測れていない量を「何を測れば何が決まるか」の形
で返す。

---

## 2. 理論

### 2.1 蒸発冷却 — truncated Boltzmann

蒸発冷却は「熱い原子を捨て、残りが再熱化して冷える」以外のことをしていない。定量化の
標準理論は [Luiten, Reynolds & Walraven, PRA **53**, 381 (1996)](https://pure.uva.nl/ws/files/2151312/2229_23687y.pdf)
（LRW）である。

十分な**エルゴード性**（位相空間分布がエネルギーのみの関数）と、エネルギー非依存の
s 波断面積を仮定して運動論方程式を積分すると、分布はトラップ深さで**切断された
Boltzmann 分布**でよく表される。切断パラメータを

$$\eta \equiv \frac{U}{k_B T}$$

と置くと、熱力学量も蒸発による粒子・エネルギー損失率も閉じた形で書ける。この
tree の 0 次元モデルはこの LRW 率を**全 η で**（不完全ガンマ関数の閉形式で）使う:

$$\frac{dN}{dt}\Big|_{\rm ev} = -N\,\gamma_{\rm el}\cdot
e^{-\eta}\frac{\eta P(2,\eta) - 3P(3,\eta)}{P(2,\eta)^2},\qquad
\gamma_{\rm el} = \frac{n_0\sigma\bar v}{\sqrt2}$$

$P(2,\eta) = 1-e^{-\eta}(1+\eta)$、$P(3,\eta)=1-e^{-\eta}(1+\eta+\eta^2/2)$。
大きい η では教科書の $\sim(\eta-3)e^{-\eta}$ に落ちるが、**低 η でも正のまま**である
のが重要で、よく使われる簡略形 $(\eta-4)e^{-\eta}$ は η < 4 で符号が反転し「原子が
増える」という非物理を与える。Eu の実験は η ≈ 2–4 の領域で走っているので（§4）、
この違いは飾りではない。

冷却則はエネルギー収支から出る:

$$\frac{d\ln T}{d\ln N} = \frac{\bar\varepsilon - 3}{3},\qquad
\bar\varepsilon = 3\frac{1-P(4,\eta)}{1-P(3,\eta)}\ \ (\approx \eta+1)$$

（O'Hara ら PRA **64**, 051403 (2001) のエネルギー収支）。加えてトラップ周波数が動く場合
は断熱不変量 $E\propto\bar\omega$ から $d\ln T = d\ln\bar\omega$ の項が入る。これを
落とすと、最適化器は「トラップを締め直して位相空間密度を無料で跳ね上げる」という
存在しない経路を必ず見つける。

### 2.2 runaway 条件

蒸発の成否は「良い衝突と悪い衝突の比」

$$R = \frac{\Gamma_{\rm el}}{\Gamma_{\rm bg} + \Gamma_{\rm 3body}}$$

で決まる。弾性衝突率が蒸発中に**増え続ける**（runaway）ためには
$R > R_{\min} = \lambda(\eta)/(\alpha(\eta)-1)$ が要る（Ketterle & van Druten の
スケーリング理論）。目安は $R \gtrsim 10^2$–$10^3$。

光双極子トラップは本来 runaway に不利である。ビーム強度を下げると深さ**と**閉じ込め
が同時に緩むので、密度が落ちて衝突率が下がる。この難点は交差トラップで深さと締まりを
独立に振ることで回避できる（[arXiv:0903.2745](https://arxiv.org/pdf/0903.2745)、
[arXiv:1011.4372](https://ar5iv.labs.arxiv.org/html/1011.4372)）。Eu の euv3 トラップは
この意味では**衝突的に非常に良い** — 我々の計測で `collision_ratio_R ≈ 6.4×10³`、
原子あたり衝突数 ≈ 6.7×10³、γ_el ≈ 12 kHz、`runaway = true`（**measured**、型 A/B、
`evaporation_diagnostics`）。**問題は R ではなく η である**（§4）。

### 2.3 損失の三つ巴 — なぜ最低スピン状態で蒸発するのか

| 過程 | 密度依存 | Eu での状況 |
|---|---|---|
| 1 体（背景ガス衝突） | $n^0$ | τ_bg > 150 s（2021 博論 §6）。7 s ランプでは無視できる |
| 2 体（双極子緩和） | $n^1$ | **|F=6, m=−6⟩ に偏極していれば禁止** — 下に落ちる先が無い |
| 3 体（再結合） | $n^2$ | **主犯。**凝縮体は密なのでこれが最終原子数を決める |

2 体が消えているのは幸運ではなく設計である。強磁性原子では双極子緩和（Zeeman エネル
ギーを運動エネルギーに変える spin-flip 衝突）がスピン混合気体の支配的損失で、一般に
磁場とともに増える。だから Cr / Er / Dy / Eu の蒸発は例外なく**最低 Zeeman 副準位に
偏極して光トラップ中で**行う。この配置ではエネルギー保存が緩和を禁じ、弾性衝突だけが
残る。

ただし stretched state でも損失は featureless ではない。Er / Dy は強い異方的ポテンシャル
に由来する共鳴損失を密に持つ。Eu は L = 0・⁸S₇/₂ なので共鳴は**疎**で（0–34 G に
約 25 本、~0.7 本/G）、Dy/Er/Tm の 3–26 本/G と違ってカオス的でないと予想される
（2021 博論 §7.3、**assumed**）。実際 2021 博論は蒸発の磁場を **3.0 G**（低損失窓）に
選んでおり、1.3 G と 3.5 G には深い損失がある。

### 2.4 三体再結合の普遍則と Efimov

三体再結合率は零距離極限で普遍的な形を取る。浅い二量体への再結合は

$$K_3 = 3C\,\frac{\hbar a_s^4}{m},\qquad
C = 67.1\,\sin^2\!\big[s_0\ln(a\Lambda^*) + 0.19\big]$$

で、係数は **0 から約 67 まで log 周期的に振動する**（Efimov 物理。$s_0 \simeq 1.00624$）。
零点は破壊的干渉（再結合極小）、極大は建設的干渉に対応する。三体パラメータ $\Lambda^*$
は自由ではなく、van der Waals 普遍性により $a_- \approx -9.7\,r_{\rm vdW}$ に固定される
ことが多くの原子種で確かめられている。

**この帯が Eu にとって何を意味するか（自分で計算できる）。** $a_s = 110\,a_B$、
$m = 151\,u$ を入れると

$$K_3^{\max} = 3\times 67.1\times\frac{\hbar a_s^4}{m} = 9.7\times10^{-41}\ \mathrm{m^6/s}$$

つまり **Eu の $K_3$ は普遍則の下では $10^{-40}$ m⁶/s を超えられない**（**proven**、
上式の直接評価。§5.6 でこれが効く）。

弾性は $\sigma = 8\pi a_s^2$ と $a_s^2$ どまりなのに三体は $a_s^4$ なので、Feshbach で
$a_s$ を下げると損失が蒸発効率より速く落ちる — Er/Dy の常套手段であり、Eu でも
1.32 G の共鳴が使える見込みがある。ただし共鳴近傍では上の log 周期変調が効くので、
「$a_s$ を 1/4 にすれば $K_3$ が 1/256」は**滑らかな包絡線の上限**であって、実測された
曲線ではない。

### 2.5 三体アトラクタ — この問題の芯

凝縮体は Thomas–Fermi なので $n(r) = n_0(1-r^2/R^2)$。三体損失に必要なのは
**平均二乗**密度で、Beta 積分から

$$\langle n^2\rangle \equiv \frac{\int n^3}{\int n}
= n_0^2\,\frac{B(3/2,4)}{B(3/2,2)} = \frac{8}{21}\,n_0^2$$

（**proven**。よく間違える $4/7$ は $\langle n\rangle/n_0 = \int n^2/\int n$ の方であり、
実際この tree でも 2026-07 まで $4/7$ を使っていた — §6）。$n_0\propto N_0^{2/5}$ だから

$$\frac{dN_0}{dt} = -\gamma N_0^{9/5},\qquad
N_0(t) = \Big[N_0(0)^{-4/5} + \tfrac45\gamma t\Big]^{-5/4}
\ \xrightarrow{\gamma t \gg 1}\ \Big[\tfrac45\gamma t\Big]^{-5/4}$$

**指数が 1 を超えているのが全てである。** 右辺から $N_0(0)$ が消える — 最終的な凝縮体
数は「何個入れたか」を忘れ、「$\gamma$ の履歴」だけで決まる。倍ロードしても倍にならない。

$\gamma\propto n_0^2\propto\bar\omega^{12/5}$ なので、アトラクタ値は
$\propto\bar\omega^{-3}$。**凝縮体が形成される瞬間にトラップが緩いほど、最終 BEC は
急激に増える。** これが「希薄に保て」という最適化指針の全根拠であり、2021 博論が経験
的に見つけた「最終段で vODT を ¼ に緩める」と同じことを言っている。

そして最適ランプの定式化も出る: $N_0^{-4/5}(t) = \int \tfrac45\gamma(t')dt'$ なので、
**最適ランプは $\int\gamma\,dt$ を最小化するランプである**。

### 2.6 凝縮体は「育つ」— 熱力学ではなく速度論

ここまでは全て熱力学と損失である。しかし凝縮体は瞬時に現れない。

- **Kagan–Svistunov の多段シナリオ**: ①非平衡密度ゆらぎの抑制 → ②準凝縮体（位相はまだ
  乱れている）の出現 → ③長距離秩序の確立。①②は弾性衝突が支配する**運動論的段階**で、
  時定数は衝突時間 $\tau_{\rm col}=(n\sigma v_T)^{-1}$。③は準凝縮体の合体という
  **コヒーレント段階**。
- **Gardiner–Zoller の量子運動論**（QKT I–VII、PRA 55, 2902 (1997) ほか）は、凝縮体
  準位への流入が**ボース増幅**されるため成長曲線が S 字を描くと予言した。
- [Miesner *et al.*, Science **279**, 1005 (1998)](https://www.science.org/doi/10.1126/science.279.5353.1005)
  がそれを Na で実測し、[Gardiner *et al.*, PRL **81**, 5266 (1998)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.81.5266)
  が理論と突き合わせた。

**なぜこれが我々の問題の中心なのか。** 0 次元モデルは「その瞬間の (N, T) での平衡分割」
しか知らないので、**準静的**である。ランプが $1/\gamma_{\rm growth}$ より速ければ凝縮体
は平衡値に追いつけない。「最適化された速いランプが本当に原子を届けるのか」を決めるのは
この遅れであり、0 次元モデルは**原理的にそれを出せない**。§5.3 はまさにここで詰まる。

### 2.7 古典場と SPGPE

低エネルギー側の多数のモードは占有数が 1 を大きく超えるので、古典場（c-field）として
扱える。標準的な枠組みは [Blakie, Bradley, Davis, Ballagh & Gardiner, Adv. Phys. **57**,
363 (2008)](https://arxiv.org/abs/0809.1487) にまとまっている。

場はエネルギー $\epsilon\le\epsilon_{\rm cut}$ の **C 領域**を占め、その上は
$(\mu, T)$ の貯槽 = **I 領域**として扱う。両者は物理的に異なる 2 過程で結合する
（[Rooney, Blakie & Bradley, PRA **86**, 053634 (2012)](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.86.053634)、
[arXiv:1210.0952](https://arxiv.org/abs/1210.0952)）:

| 過程 | 機構 | 保存 | アンサンブル |
|---|---|---|---|
| **growth**（number damping） | I の 2 原子が衝突し 1 個が C に入る | — | grand canonical |
| **scattering**（energy damping） | C の原子と I の原子がエネルギーを交換 | $N_C$ を**厳密に**保存 | canonical |

$$d\psi|_\gamma = \mathcal P\{\gamma(\mu-\mathcal L)\psi\,dt + dW_\gamma\},\quad
\langle dW^*_\gamma dW_\gamma\rangle = 2\gamma T\delta_C dt$$

$$d\psi|_{\mathcal M} = \mathcal P\{-iV_{\mathcal M}\psi\,dt + i\psi\,dU\},\quad
\bar{\mathcal M} = \frac{16\pi a_s^2}{e^{(\epsilon_{\rm cut}-\mu)/T}-1}$$

**この 2 つの係数は貯槽から計算できる**（Rooney Eq. 19, 26）ので、$\gamma$ は
チューニングノブではない。Eu の蒸発領域では $\bar{\mathcal M}\approx3\times10^{-3}$ に
対し $\gamma\approx7\times10^{-4}$ で、**scattering の方が大きい** — 補正ではない。

我々の実装（`src/solvers/spgpe.jl`）は Rooney らの公表係数 $(\bar\gamma,\bar{\mathcal M})
= (1.5, 2.7)\times10^{-4}$ を単一の整合した $\epsilon_{\rm cut}-\mu\approx0.35\,k_BT$ で
再現する（**measured**、型 **C** — 1 パラメータが 2 つの独立な数に拘束される）。

**FDT が効く。** 成長ノイズが $\sqrt{2\gamma T}$ なので揺動散逸定理が減衰とノイズを
結び、$\gamma$ は平衡に**達する速さ**しか変えない。平衡そのものは動かせない。これは
§5.3 で「γ を上げれば凝縮するのでは」という自然な仮説を潰す。

---

## 3. モデルの三層構造

**一つのモデルで蒸発から凝縮まで通すことはできない。** 50 µK では内部温度 T = 1762、
$\epsilon_{\rm cut}\sim5290$、これを解像するには **~520³** 格子が要る（DDI つき 48³ で
既に 460 ms/step なので 1300 倍）。したがって分業する:

| 層 | 何を担うか | 何を出すか | 限界 |
|---|---|---|---|
| **① 0 次元 LRW モデル**<br>`src/solvers/evaporation/` | 50 µK → 縮退までの冷却 | $N(t), T(t), \rho(t)$ | 準静的。空間も形成動力学も無い |
| **② 半古典 HF 制約**<br>`mu_from_total_lda` | その (N,T) で**平衡なら**何個凝縮するか | $\mu_{\rm eq}, N_0^{\rm eq}, f_0$ | 平衡であって動力学ではない |
| **③ 完全 SPGPE**<br>`src/solvers/spgpe.jl` | 場が実際に追いつくか | $N_0(t)$、遅れ | ランプ全体は覆えない。cutoff 依存 |

①→③ の引き継ぎでは $(N, T)$ **だけ**が渡る。だから $N_{\rm total}(t)$ は最後まで
0 次元由来で、$K_3$ の系統誤差を持ち続ける — ただし $K_3$ は総数を動かすだけで、
凝縮の有無は決めない。

**② の中身**（Popov / Zaremba–Griffin–Nikuni の標準形。
[Giorgini, Pitaevskii & Stringari](https://arxiv.org/pdf/cond-mat/9704014)）:

$$\mu_{\rm eff}(r) = \mu - V(r) - 2c_0\big[n_c(r)+\tilde n(r)\big],\qquad
N_0(\mu) + \tilde n_C(\mu) + N_I(\mu) = N_{\rm total}$$

交換因子 2 は熱密度のみに掛かる。凝縮体内部では Thomas–Fermi が
$\mu_{\rm eff}=-c_0n_c\le0$ を与えるので発散しない。**$N_0$ は出力**である —
熱的領域が取り分を取った後に残るもの。

> **grand-canonical の罠。** SPGPE に $\mu$ を与えることは $N_0$ を与えることに等しい
> （$\mu<\varepsilon_0$ なら凝縮は不可能、$\mu>\varepsilon_0$ なら
> $\mu=\varepsilon_0+c_0n_0$ が平衡サイズを**決めてしまう**）。$\mu$ を何から導いた
> かは関係ない。だから「Eu は BEC を作るか、何個か」は $\mu$ 規定の配置では
> **原理的に答えられない**。これが ② を作った理由である。

---

## 4. 較正 — エポックを混ぜてはならない

装置はエポック間で変わる。2022 PRL のトラップ**周波数**と 2023 ノートの**深さ**を
混ぜたことがあり、5.6 倍の偽の分極率不一致を生んだ。**規則: エポックを 1 つ選ぶ。**

| エポック | 深さ係数 | 何に使うか |
|---|---|---|
| **2021 博論**（Miyazawa） | ~35 µK/W | **物理の検証**（完全で自己無矛盾。α, γ_evap=3.6, T_c が揃う） |
| **2022 PRL** | 350 µK @ 10 W | 型 C の照合（5.02×10⁴） |
| 2023 ノート | **9.4 µK/W**（劣化。IR ファイバ出力低下） | 使わない |
| **2025 EdH 世代**（Matsui） | — | **本来最適化すべき相手。ランプは博論にしか無く未入手** |

**理論で決まるもの vs 装置ごとに測るもの:**

| 理論（フィット無し） | 装置ごとに測る |
|---|---|
| 蒸発率 $V_{\rm evap}/V_{\rm eff}(\eta)$（3D Luiten） | ビームウエスト |
| 余剰エネルギー $\bar\kappa(\eta)$ | 分極率 α（トラップ周波数 1 点から） |
| ピーク密度 $n_0(N,T,\bar\omega)$ | FORT パワーランプ |
| $T_c(N,\bar\omega)$、凝縮体分割 | ロード直後の $N_0, T_0$ |
| 衝突率 $\gamma_{\rm el}$（$a_s$ 既知） | $K_3$、$\tau_{\rm bg}$、レビテーション |

**パラメータフリーの検証（型 C、measured）**: 2021 博論に対し、`evap_scale = 1`・
3D Luiten 率で蒸発効率 $\gamma_{\rm eff} = 3.63$ 対 実測 3.6（**0.8 %**）。
これはエポック非依存の物理なので、この一致が「モデルの物理は正しい」の主柱である。

**そして η が低い。** 既定値では `eta_start = 2.07` — 蒸発が始まる下限 η ≈ 4 を**下回って
いる**。2023-07 のノートは 7 W 単ビームで η_start = 3.7 を直接測り、その領域を「とても
厳しい」と書いている。$T_0$ だけ差し替えても直らない（それはエポック混合になる):

| 自己無矛盾な選択 | η_start |
|---|---|
| 2022 トラップ + $T_0$ = 50 µK | **2.07** |
| 2023 トラップ + $T_0$ = 18 µK | **2.02** |
| *混合*: 2022 トラップ + 2023 $T_0$ | 5.75（無効） |

**設計上の帰結（measured、型 B）**: 現行 ~53.6 µm のウエストを **40–45 µm に絞る**と
ロード時 η ≈ 5（効率的な領域）に上がり、7 W ホールドで η = 8 に ~2 s で到達、保持率
~29 % → ~50 %。深さ ∝ 1/w²、密度 ∝ 1/w⁴ が両方効く。

![waist design](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/docs/guides/figures/eu_evaporation_waist_design.png)

---

## 5. 分かったこと

### 5.1 熱力学の的 — ランプはピークで止めろ

半古典 HF 制約（§3 ②）を euv3 軌道の全点で解くと:

| $t$ (s) | $N$ | $T$ (nK) | $\mu_{\rm eq}$ | $N_0^{\rm eq}$ | $f_0$ |
|---|---|---|---|---|---|
| 1.594 | 8.60e4 | 780 | 7.33 | 2.35e4 | 0.27 |
| **1.702** | — | — | — | **4.41e4** | — |
| 1.859 | 1.29e4 | 197 | 4.83 | 1.15e4 | 0.89 |
| 2.390 | 3576 | 64 | 2.95 | 3513 | 0.98 |

**ピークは $t = 1.70$ s で $N_0 = 4.41\times10^4$ — 実測 $5.02\times10^4$ の 88 %**
（**measured**、型 **C**）。そこから単調に落ちて終端で $3.5\times10^3$。

> **つまりランプを最後まで走らせると凝縮体を捨てている。** 1.70 s を過ぎると損失が
> 冷却に勝つ。0 次元モデルの終端値 1789（実測の 3.6 %）は**曲線の間違った端の値**で
> あって、モデルの失敗ではない。

これは実験に直接渡せる結論である: **蒸発をピークで止めろ**。

### 5.2 ランプを半分にすると的が +36 % 動く

`FortRamp` の時間軸を伸縮させ（ビームパワーは同一）、同じ制約でピーク $N_0$ を読む:

| slow | 所要時間 | $N_0^{\rm peak}$ | 衝突数 / e-fold | 妥当性 |
|---|---|---|---|---|
| 0.05× | 0.12 s | 3.29e4 | 0.020 | **無効** |
| 0.20× | 0.48 s | 3.41e4 | 0.054 | **無効** |
| 0.30× | 0.72 s | 5.99e4 | 30.6 | OK |
| **0.50×** | **1.2 s** | **6.01e4** | 74.2 | OK |
| 1.00× | 2.4 s | 4.41e4 | 122 | OK |
| 2.00× | 4.8 s | 2.83e4 | 161 | OK |

**半分にして +36 %**（4.41e4 → 6.01e4、実測 5.02×10⁴ を上回る）。最適は 0.3–0.5× の
広い谷（**measured**、型 B）。

**速い端は物理ではない。** `condensate.jl` は準静的二成分蒸発を仮定しており、0.3× より
速いと深さが再熱化を追い越す — e-folding あたり弾性衝突 0.02–0.05 に対し、要求は数回。
$N_0^{\rm peak}$ が非単調になる（3.29 → 1.85 → 1.64 → 3.41e4）のがまさにその領域で、
これは**モデルを仮定の外で問うたときの見た目**である。だから妥当性の列がある。

**独立な計器が同じ方向を指す。** 別途 0 次元 BO を（duration / final-power / time-warp
の 3 パラメータで）走らせると、duration は単調で最短側が最良、$\approx0.4\times$ で
$+42\%$。さらに有限蒸発率ペナルティ（深さを蒸発が追いつけない速さで下げると、選択的
蒸発でなく非選択的な**こぼれ**になる）を入れると knife-edge が**内部最適 $\approx0.6\times$**
に変わり $+22\%$、$0.4\times$ より速いと BEC に到達しない。三つの独立な読みが
「0.4–0.6× が良い」で揃っている。

![ramp duration with the non-equilibrium penalty](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/docs/guides/figures/eu_ft_evap_noneq.png)

### 5.3 古典場はそこに到達しない — そして γ は問い方が間違い

制約が「4×10⁴ 個許す」と言っている条件で SPGPE を走らせると:

| | 場 | 制約 |
|---|---|---|
| C 領域の熱的成分（終端） | 34 | 51 |
| 凝縮体 $N_0$（終端） | **0.071** | **3498** |

制約は全 4977 制御ステップで充足されている。**熱的モードは 30 % 以内で追従し、凝縮
モードだけが全く立たない。** 壊れたエンジンなら両方外すので、失敗しているのは
特異的に凝縮体成長である（成長率は $2\gamma(\mu-\varepsilon_0)$）。

**γ を上げても駄目で、上げられるはずもない**（§2.7 の FDT）。10× で C 領域は雲の 94 %
（2.28e4 / 2.43e4）まで埋まり — つまり場は γ に正しく応答している — それでも
$N_0 = 7.2$。100× は NaN。

**ランプが原因である。** ランプ終端の条件（$\mu=2.95$、$T=2.28$、$\epsilon_{\rm cut}=8.34$）
に**固定**して熱的シードから走らせると:

| $t$ | 400 | 1200 | 4000 |
|---|---|---|---|
| $N_0$ | 1231 | 1610 | **1761** |
| $f_0$ | 0.43 | 0.55 | **0.56** |

**$f_0 = 0.56$ まで凝縮し、まだ上昇中** — ランプ走査が $N_0 = 0.071$ で終わるのと
**同じ条件で**である。差は**場が何を持ってそこに到達するか**: 固定点の走りは C 領域に
2858 個持って始まり、ランプの走りは **34 個**で到達する。

**律速は引き継ぎ点で違う。** 軌道時刻を揃え、C 領域の個数がほぼ等しい 2 点を比べる:

| 引き継ぎ | 開始 $N_C$ | $t\approx7100$ での $N_C$ | 失った割合 | $N_0$ |
|---|---|---|---|---|
| 1.73 s | 2397 | 606 | **75 %** | 0.37 |
| 1.85 s | 657 | 580 | **12 %** | **10.8** |

同じ原子数、**30 倍の凝縮体**。しかも 1.73 s の方が長く走っている（時間不足ではない）。

- **早い引き継ぎ** — $\epsilon_{\rm cut}=31$ から縮む区間で C 領域の 3/4 を失う。
  射影が貯槽の補充より速く原子を抜く。**個数律速。**
- **遅い引き継ぎ** — $N_C$ は軌道と cutoff で決まり、同じ $(N,T)$ 経路を 3 倍遅くしても
  ほとんど動かない（580→590, 444→446, 363→355）。変わるのはその**コヒーレントな割合**。
  **コヒーレンス律速。**

### 5.4 的を 2 倍にしても場は動かない — 0.05σ

§5.2 が言う「半分にすれば +36 %」を、場は回収するか。3 seed ずつ:

| ランプ | seeds | 平均 ± sd | 平衡値 |
|---|---|---|---|
| 0.5× | 27.8 / 56.3 / 39.2 | **41.1 ± 14.3** | **7102** |
| 1.0× | 39.7 / 31.8 / 53.4 | **41.6 ± 10.9** | 3498 |

差 $0.5\pm10.4$ = **0.05σ**（**measured**、型 B）。熱力学の的を 2 倍にしても、場の
凝縮体は 41 個のまま動かない。

> **ランプの速さは的だけを動かし、凝縮体を動かさない。ここでの律速は場の側にある。**

### 5.5 トラップ整形 — 密度と係数の 2 軸

（0 次元、**indicated**〜**measured**。§5.1–5.4 とは別の設問で、**ランプの上に乗る**）

| 軸 | ノブ | 効果 | 制約 |
|---|---|---|---|
| 深さ $U(t)$ | FORT パワー | 蒸発を駆動 | 冷えること |
| 締まり $\bar\omega(t)$ | ウエスト $m_\omega(t)$ | $\gamma\propto\bar\omega^{12/5}$ | **重力の床** $m_\omega\gtrsim0.6$ |
| 相互作用 $a_s(t)$ | Feshbach | $K_3\propto a_s^4$ | 融解 / 共鳴近傍の損失 |

最適プロトコルは「**形成まで両方保持し、形成後に両方捨てる**」: $m_\omega\to0.60$
（ウエストを ~1.7 倍に開く）＋ $a_s\to0.25\,a_s^0$（$K_3\to0.004\,K_3^0$）で
**$N_0$ 利得 1.63×**。

![optimal protocol](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/figs/eu_evaporation_optimization/optimal_protocol.png)

**重力が上限を切る。** 実 euv3 交差トラップの深さを重力込みで写像すると、重力が深さの
65–87 % を奪い、$\bar\omega\approx114$ Hz（$m_\omega\approx0.6$）より緩いと障壁が崩壊
して原子がこぼれる。垂直 ODT があるおかげで 0.6 まで行ける（単ビームなら 0.84 で
こぼれる）。$m_\omega\to0.1$ の「もっと良い最適解」は完全にこぼれ領域であり、実現できない。

![gravity limit](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/figs/eu_evaporation_optimization/gravity_limit.png)

**3D で機構が確認されている。** 有限温度 Stoof-SGPE（実 $K_3$ 損失、熱雲つき）で、
形成後に緩めたトラップの方が凝縮体を保持する — 48³ で 1.28×、0 次元のウエスト分
1.27× と一致（**measured**、型 A/B）。ただし SGPE 側は対称調和トラップ（重力無し）
かつ Feshbach 軸を持たないので、**確認されたのはウエスト機構のみ**である。

さらに有限温度側からの独立な結論として、形成後の減圧は**断熱でなければならない**:
突然の箱解放は全損失を最も減らすのに凝縮体を破壊する（$N_0\to1152$）のに対し、断熱
モーフは保つ（7898、HOLD の 7653 より上）。調和トラップだけで使えるレシピは
$\bar\omega_{\rm final}\approx0.6\,\bar\omega_{\rm form}$、**+15.9 %**。

![two-stage recipe](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/docs/guides/figures/eu_ft_recipe.png)

### 5.6 $K_3$ — 帯の外にあり、これはモデル欠陥である

$K_3$ の値がこの arc で最も混乱した量なので、出所ごとに並べる:

| 値 (m⁶/s) | 出所 | 種別 |
|---|---|---|
| **1.2×10⁻⁴¹** | 2021 博論、BEC の 1/e 寿命 1.4 s から直接（thesis の $L\sim10^{-29}$ cm⁶/s と一致） | **直接測定** |
| 4.6×10⁻⁴² | 同エポックで実測 1.5×10⁴ を再現する実効値 | フィット |
| 1.61×10⁻⁴⁰ | `euv3_defaults` の出荷既定値（5.02×10⁴ を再現する 1 パラメータフィット） | フィット |
| 2.45–2.74×10⁻⁴⁰ | 補正済み LRW 率で実測終端に達するのに必要な値 | フィット |
| **≤ 9.7×10⁻⁴¹** | **普遍 van der Waals 帯の上限**（§2.4、$C\le67$） | **理論** |

**どの $K_3$ も帯の中で実測終端を再現しない。** 必要な 2.45–2.74×10⁻⁴⁰ は帯の上端の
2.5 倍以上であり、出荷既定値の 1.61×10⁻⁴⁰ すら帯を超えていて、なお 1.31 倍過大予測する。
つまり**終端のずれはチューニングできるパラメータではなくモデルの欠陥である**
（**measured**、型 C）。「パラメータフリーで実測を挟む予言」はここでは手に入らない。

![K3 band exclusion](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/docs/guides/figures/eu_evap_k3_band_exclusion.png)

**欠陥の場所は特定されている。** 独立な検証で、$K_3$ の**損失則そのものは正しい**:
閉じた系で純粋凝縮体を $K_3$ だけで崩壊させると 3D ab-initio が $N_0^{1.796}$、
0 次元の予言が $N_0^{1.800}$（48³、**measured**、型 A/B）。密度分布も深い TF で ~2 % 精度。
残るのは**形成の動力学** — 0 次元はまだ締まった罠（$\bar\omega\approx444$ Hz、
$\tau_{3b}\approx0.6$ s）で BEC を作らせてしまう。これは §5.3 が SPGPE で直接見ている
ものと同じ穴である。

**そして「実効 $K_3$」が 2 エポック間で 53 倍動く**（4.6×10⁻⁴² 対 2.45×10⁻⁴⁰）。同じ
装置の 2 世代を同じ物理定数で説明できていないので、これは物理定数ではなく症状である。
*（注意: 2 つは異なるコード状態・異なるランプで求めた値なので、厳密な同条件比較では
ない。**open** として §7 に置く。）*

### 5.7 現行ランプでの絶対値照合

実際の 2020-12 のラボ蒸発シーケンス（`基底状態MOT_20201210更新.js` の literal な
ランプ: hFORT 10 W → 0.135 W を 7.35 s、vFORT 0 → max）を 0 次元モデルに通すと
$N_{\rm BEC}\approx7\times10^3$、$T\approx110$ nK、凝縮体分率 0.96、BEC 形成は遅く
~6.4 s。これは 2020-12 世代の実測窓（博論の初 BEC 3×10³ → 最適化後 1.5×10⁴）の
中にある（**measured**、型 C）。

![real lab ramp](https://raw.githubusercontent.com/KozumaLaboratory/BEC-simulation/main/figs/eu_evaporation_optimization/js_lab_ramp.png)

**規模感**: ランプが $10^6\to10^4$ の重い仕事をし、整形レバー（ウエスト + Feshbach、
~1.5×）はその**上に乗る**。

---

## 6. 撤回の記録

同じ数字が復活しないよう、機構ごと残す。**この節は失敗談ではなく、どの読み方が
どういう形で間違えたかの分類である。**

| 撤回された主張 | 実際 | 機構 |
|---|---|---|
| 凝縮体の $\langle n^2\rangle = \frac47 n_0^2$ | $\frac{8}{21}n_0^2$ | $4/7$ は $\langle n\rangle/n_0$ で**モーメントが違う**。1.5 倍の過剰損失。最適化利得も 1.46× → **1.63×** に動いた |
| 直接 $K_3$ と実効 $K_3$ の食い違いは 10× | **2.6×** | 2 つのコード規約（event-rate `−3K₃⟨n²⟩N` と atoms-lost）が混ざり、手計算だけ片方を使っていた。規約を 1 か所で宣言していれば起きない |
| 「energy damping は欠陥がある / growth 問題では切れ」の根拠 | 根拠は誤りだったが**結論は正しかった** | 射影ステップの原子数損失は**ノイズ off なら一度きり**（種の C 領域外重みに等しい）。だが production はノイズ on で、そこでは**率**（4 倍のステップで比 4.04）。最初の撤回は広すぎた |
| 射影の原子数損失が growth 停滞の原因 | **違う** | full と growth-only は射影の 2 チャネルとも 1 % 以内で一致しながら、片方は 2.6 倍に育ち片方は 1/4 に落ちる。**共通コストは分岐した結果を作れない**（#418） |
| ランプを緩めると 7 倍 | **逆転する** | 1 走査の最初の 2 点だけを見ていた。6 点まで見ると 3 点目で 1× が追い越し $f_0=0.255$ まで積む |
| ランプを半分にすると悪化 | **0.05σ、差は無い** | 1 seed の 27.8 対 39.7。seed 間ばらつき ±12 が同じ大きさ。**主張を出す前に seed を振って止めた** |
| γ 走査が「どの γ でも $N_0\approx0$」 | 推定器のバグ | $N_0$ 推定器が `psi[:,:,:,1]` を読む一方、`thermal_cfield!` は最終成分に種を置く。$D=13$ で空配列を射影していた。現在は $D=1,3,13$ の既知 TF 状態に対し 1.00000 を返すことを確認済み |
| $N_0$ を最大 $k$ モードの占有で測る | 22 倍過小評価 | トラップされた凝縮体は $\|k\|\lesssim1/R_{\rm TF}$ に広がる。**凝縮モードとの重なりで測れ** |
| 「$\eta$ は 4.5–11 の妥当な範囲」 | **2.07** | 4 か所に書かれていた。この文書が「実行せよ」と指示している当の呼び出しで判明 |
| 「$T_0$ を測り直せば $\eta$ は直る」 | 直らない | 2023 の $T_0$ と 2022 のトラップを混ぜているだけ。両方揃えるとどちらも ≈ 2 |

---

## 7. 未解決

| # | 何が分かっていないか | 状態 |
|---|---|---|
| 1 | **なぜ c-field の凝縮モードが立たないのか。** 早い引き継ぎの個数律速と遅い引き継ぎのコヒーレンス律速まで分離済み。射影・cutoff 運動・energy damping 一般は除外済み | **open**、#418 |
| 2 | 残る容疑者: F=6 スピノル構造・DDI（unpadded kernel）・$\mu_\psi$ が $\mu_{\rm res}$ に追随して駆動 $2\gamma(\mu_{\rm res}-\mu_\psi)$ が潰れること。本命は 3 番目 | **open** |
| 3 | 実効 $K_3$ が 2 エポック間で 53 倍動く（§5.6）。同条件比較ではないので、まず同じコード状態で引き直す必要がある | **open** |
| 4 | **2025 世代のランプが手元に無い**（Matsui 博論、arXiv 外）。最適化すべき相手の入力が欠けている | **blocked** |
| 5 | 古典場の絶対平衡 $N_0$ は cutoff 収束しない（64³/96³ 走査で単調減少、格子細分でも平坦化しない）。**固定 $k_{\rm cut}$ での相対比較にのみ使える** | **既知の限界** |
| 6 | 強結合 SPGPE 平衡が $c_0=0.19$ で Rayleigh–Jeans の 2.29 倍（`@test_broken`） | **open**、#305 |
| 7 | 双極子緩和率・技術的加熱率はモデルで 0。後者は測定可能量（RIN × $\nu_r^2$） | **未実装** |
| 8 | 蒸発 arc のうち**トラップ整形（§5.5）が台帳 `docs/campaign/claims.toml` に未流入**。1.63× の利得・重力の床・3D SGPE の 1.28× は、scope も uncertainty も evidence status もフィールドとして書かれていない | **open**（`eu-evap-trap-shaping-gain-not-poured`） |

---

## 8. 実験室に測ってほしいもの

**優先順（レバーの大きさ順）。** 括弧内は我々の側の根拠。

1. **$\bar\omega$ を 1 % で**（双極子モード分光）。模擬測定でフィット系統誤差ゼロ、
   COM ノイズ 10 % でも ~10 shot で 1 % 未満。**条件は 3 トラップ周期あたり 10 shot 以上** —
   6 shot はエイリアスして ~13 % になる。これが $K_3$ の密度較正（±20 %）を統計誤差
   （~4 %）に変える。
2. **$K_3$ を BEC 崩壊 $N_0(t)$ から**（$\bar\omega$ 既知の下で）。合成データに解析的
   三体則を当て直すとバイアスゼロ、$\sigma(K_3)/K_3\approx3$–5 %（10–20 shot、原子数
   ノイズ 3–5 %）。ただし $\bar\omega$ が 5 % しか分かっていないと ~13 % に悪化する
   （$K_3\propto\bar\omega^{-2.4}$）。$N_{\rm BEC}$ の分散の 66 % がここ。
3. **現行エポックの 4 点セット**: ①既知パワーでのトラップ周波数、②ロード直後の
   $N_0, T_0$、③現行ランプ（H/V パワー対時間）、④達成 BEC 原子数。これで
   パラメータフリーのモデルが**現行装置**を予言・最適化できる。
4. **ランプ速度走査**（7 W 終端を 2 倍遅く / 2 倍速く再取得）。残差が率律速（s 波
   ユニタリ性）か加熱律速かを**符号で**分ける — 遅くして colder なら前者、
   同じか warmer なら後者。1 回の走査で決着する。
5. **$c_1$ は単一のスピン混合トレースからは取れない**（$c_{dd}/c_1\approx47$ で DDI が
   支配的）。だが**トラップ縦横比 $\lambda$ が直交レバーになる**（DDI は異方的、$c_1$ は
   等方的）: $\lambda\in\{0.5,1,2\}$ で DDI 由来の振幅シフトが $-4/-25/-46$ %。Fisher
   行列で見ると単一 $\lambda$ は完全縮退（$\sigma(c_1)\to\infty$）、**2 幾何（葉巻＋等方）で
   $\sigma(c_1)/c_1\approx4.5$ %**。

**実験側に返せる予言（今すぐ）:**

- **蒸発を $t\approx1.70$ s（ピーク）で止める。** 最後まで走らせると凝縮体を捨てている。
- **ランプを 0.4–0.6× に短縮する。** 三つの独立な計器が同じ向きを指す（+22 % 〜 +36 %）。
  ただし 0.4× より速いと非選択的こぼれになり BEC に到達しない。
- **形成後に $\bar\omega$ を 0.6 倍へ、断熱に**（+16 %）。突然の解放は凝縮体を壊す。
- **ウエストを 40–45 µm へ**（η をロード時 ~5 に上げる）。

**渡してはいけない数字**: 絶対 $N_{\rm BEC}$ の予言。$K_3$ が帯の外にあり（§5.6）、
分散寄与は $K_3$ 66 % / $a_s$ 34 %、しかも $K_3$ の 2.6 倍の系統誤差は**形成動力学の
系統誤差**なので、$K_3$ をより精密に測っても消えない。$\sigma(N_{\rm BEC}) < 15$ % には
$K_3\lesssim10$ % **かつ** $a_s\lesssim6$ % が要る。

---

## 9. 再現するには

```julia
using SpinorBEC

# ① 0 次元 LRW モデル — まず η を確認すること（この記事の §4）
res = run_euv3_evaporation()
evaporation_summary(res).eta_start          # => 2.07

trap = euv3_evap_trap(; alpha=5.88e-37, waists=[sqrt(31e-6*25e-6), 42e-6, 42e-6])
p    = EvapParams(; a_s=Eu151.a_s, tau_bg=15, K3=1.61e-40)
r    = run_evaporation(trap, euv3_evaporation_ramp(), p; N0=3.5e6, T0=50e-6)
evaporation_diagnostics(r, trap, p)          # runaway か、衝突比 R はいくつか

# ランプ最適化。物理的な族（トラップは緩める一方）は monotone の方
out = optimize_ramp_monotone(trap, p, euv3_evaporation_ramp(); N0=3.5e6, T0=50e-6)

# 較正不確かさの worst-case を最適化する（cliff を避ける）
ens = param_uncertainty_ensemble(trap, p; alpha_factors=(0.95,1.1), K3_factors=(1.0,2.0))
out = optimize_ramp_monotone(trap, p, euv3_evaporation_ramp();
                             N0=3.5e6, T0=50e-6, ensemble=ens)

# ③ SPGPE — 係数は貯槽から出る。γ はノブではない
res = SPGPEReservoir(; T=5.0, mu=2.0, a_s=0.015, k_cut=6.0)
spgpe_rates(res, 0.0)                        # (; T, mu, eps_cut, gamma, M)
```

**② 半古典 HF 制約**は `mu_from_total_lda`（`src/solvers/thermal_cfield.jl`）。
SPGPE の制御ループに繋ぐのは `number_conserving_callback`。

**関連ドキュメント**（リポジトリ側。凍結日つきのものは現況ではない）:

| 中身 | ファイル |
|---|---|
| SPGPE の全体（**現況、維持されている**） | `docs/guides/spgpe.md` |
| 0 次元モデルの使い方 | `docs/guides/evaporation_model.md`（FROZEN 2026-06-16） |
| 最適化 arc | `docs/guides/eu_evaporation_optimization.md`（FROZEN 2026-07-28） |
| エポック別較正 | `docs/guides/eu_evaporation_calibration.md`（FROZEN 2026-06-19） |
| 三体アトラクタの導出（日本語） | `docs/theory/eu_evaporation_three_body_theory.md`（FROZEN 2026-07-25） |
| 有限温度・形状最適化 | `docs/guides/eu_shape_finite_t.md` |
| 開いている先行作業の登録簿 | `docs/campaign/prior_art/eu_evaporation.md` |
| **主張の status（live / superseded / refuted / open）** | `docs/campaign/claims.toml`、`eu-evap-*` の 11 行 |

**検証**: `test/solvers/test_evaporation.jl`（fast）、`test/solvers/test_evaporation_tools.jl`（ci）、
`test/dynamics/test_spgpe.jl`（ci）、`test/dynamics/test_spgpe_reservoir.jl`（full）、
`test/gpu/test_spgpe_gpu_cpu_parity.jl`（full）。

---

## 10. 文献

**蒸発冷却の理論**
- O. J. Luiten, M. W. Reynolds, J. T. M. Walraven, *Kinetic theory of the evaporative
  cooling of a trapped gas*, [PRA **53**, 381 (1996)](https://pure.uva.nl/ws/files/2151312/2229_23687y.pdf) — truncated Boltzmann の原典
- K. M. O'Hara *et al.*, [PRA **64**, 051403 (2001)](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.64.051403) — エネルギー収支と冷却則
- K. Berg-Sørensen, [PRA **55**, 1281 (1997)](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.55.1281) — 時間依存のトラップ強度・切断エネルギーへの拡張（正誤表 PRA **56**, 3308）
- W. Ketterle, N. J. van Druten, *Evaporative cooling of trapped atoms*, Adv. At. Mol. Opt. Phys. **37**, 181 (1996) — runaway 条件 $R_{\min}=\lambda(\eta)/(\alpha(\eta)-1)$
- C. L. Hung *et al.*, [arXiv:0903.2745](https://arxiv.org/pdf/0903.2745) — 光トラップでの runaway 蒸発

**三体損失と Efimov 物理**
- E. Braaten, H.-W. Hammer, *Efimov physics in cold atoms*, [cond-mat/0612123](https://arxiv.org/pdf/cond-mat/0612123) — $K_3 = 3C\hbar a^4/m$、$C = 67.1\sin^2[\cdot]$
- J. Wang *et al.*, *Origin of the three-body parameter universality*, [arXiv:1201.1176](https://arxiv.org/pdf/1201.1176) — $a_-\approx-9.7\,r_{\rm vdW}$

**双極子緩和**
- T. Maier *et al.* / B. Pasquiou *et al.* — Cr における双極子緩和の磁場依存性
- Nature Comm. **15** (2024), [dipolar relaxation in thin layers of Dy](https://www.nature.com/articles/s41467-024-47260-1) — 遮蔽により磁場依存が反転する
- [PRA **109**, 023319 (2024)](https://arxiv.org/pdf/2310.11418) — ¹⁶²Dy の 2 体 vs 3 体損失の切り分け

**凝縮体の形成**
- Yu. Kagan, B. V. Svistunov, G. V. Shlyapnikov (1992) — 運動論的段階／コヒーレント段階
- C. W. Gardiner, P. Zoller, *Quantum kinetic theory* I–VII、[PRA **55**, 2902 (1997)](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.55.2902) ほか
- H.-J. Miesner *et al.*, *Bosonic stimulation in the formation of a BEC*, [Science **279**, 1005 (1998)](https://www.science.org/doi/10.1126/science.279.5353.1005)
- C. W. Gardiner *et al.*, [PRL **81**, 5266 (1998)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.81.5266) — 理論と実験の突き合わせ

**古典場と SPGPE**
- P. B. Blakie, A. S. Bradley, M. J. Davis, R. J. Ballagh, C. W. Gardiner,
  *Dynamics and statistical mechanics of ultra-cold Bose gases using c-field techniques*,
  [Adv. Phys. **57**, 363 (2008)](https://arxiv.org/abs/0809.1487)
- S. J. Rooney, P. B. Blakie, A. S. Bradley, *Stochastic projected Gross–Pitaevskii equation*,
  [PRA **86**, 053634 (2012)](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.86.053634) / [arXiv:1210.0952](https://arxiv.org/abs/1210.0952)
- A. S. Bradley, S. J. Rooney, R. G. McDonald, [PRA **92**, 033631 (2015)](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.92.033631) — 低次元化
- A. S. Bradley, P. B. Blakie, [PRA **90**, 023631 (2014)](https://arxiv.org/abs/1406.2029) — スピノル／多成分への一般化
- S. Giorgini, L. P. Pitaevskii, S. Stringari, [cond-mat/9704014](https://arxiv.org/pdf/cond-mat/9704014) — 半古典 Hartree–Fock（Popov）

**¹⁵¹Eu の実験**
- Y. Miyazawa, R. Inoue, H. Matsui, G. Nomura, M. Kozuma, *Bose–Einstein condensation of
  europium*, [PRL **129**, 223401 (2022)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.129.223401) / [arXiv:2207.11692](https://arxiv.org/abs/2207.11692)
- 宮澤裕貴 博士論文（2021、上妻研）— **トラップと率の較正で最も権威がある一次資料**
- H. Matsui *et al.*, Einstein–de Haas 効果、[arXiv:2504.17357](https://arxiv.org/abs/2504.17357) — 現行世代
