# PKU Financial Time Series — 北京大学金融时间序列

## Chapter 2 — Financial Data and Their Characteristics（金融数据及其特征）

### 2.1 Returns — 收益率

#### Notation — 符号

| Symbol | English | 中文 |
|---|---|---|
| P<sub>t</sub> | Asset price at time t | 当前资产价格 |
| P<sub>t-1</sub> | Previous-period price | 上一期价格 |
| p<sub>t</sub>=ln P<sub>t</sub> | Log price | 对数价格 |
| R<sub>t</sub> | Simple return | 简单收益率 |
| r<sub>t</sub> | Log return | 对数收益率 |
| R<sub>t</sub>[k],r<sub>t</sub>[k] | k-period returns | 多期收益率 |

#### Simple Return — 简单收益率

The percentage change in asset price.

```math
R_t=\frac{P_t-P_{t-1}}{P_{t-1}}=\frac{P_t}{P_{t-1}}-1
```
Here is the continuous compounding formula:

$$
FV=\lim_{m\to\infty}C\left(1+\frac{i}{m}\right)^m=Ce^i
$$


Here is the continuous compounding formula:

$$
FV=\lim_{m\to\infty}C\left(1+\frac{i}{m}\right)^m=Ce^i
$$


```math
\(\mathrm{FV} = \lim_{m \to \infty} C \left(1 + \frac{i}{m}\right)^m =\) C e^i
```





| Term | Formula |
|---|---|
| Single-period gross return — 单期毛收益率 | 1+R<sub>t</sub>=P<sub>t</sub>/P<sub>t-1</sub> |
| Multi-period gross return — 多期毛收益率 | 1+R<sub>t</sub>[k]=P<sub>t</sub>/P<sub>t-k</sub> |
| Multi-period net return — 多期净收益率 | R<sub>t</sub>[k]=P<sub>t</sub>/P<sub>t-k</sub>-1 |

#### Interest Rates and Compounding — 利率与复利

Let C = principal（本金）, i = nominal annual rate（名义年利率）, m = compounding frequency per year（每年复利次数）.

- **Discrete compounding — 离散复利:** FV=C(1+i/m)<sup>m</sup>
- **Effective annual rate (EAR) — 实际年利率:** R=(1+i/m)<sup>m</sup>-1
- **Continuous compounding — 连续复利:**


$$
FV=\lim_{m\to\infty}C\left(1+\frac{i}{m}\right)^m=Ce^i
$$





- **Geometric mean return — 几何平均收益率:**

```math
\bar R_G=\left[\prod_{t=1}^{n}(1+R_t)\right]^{1/n}-1
```

#### Log Return — 对数收益率

The natural logarithm of the price ratio.

```math
r_t=\ln\left(\frac{P_t}{P_{t-1}}\right)=\ln P_t-\ln P_{t-1}=p_t-p_{t-1}
```

**Relationship between simple and log returns — 两者关系:**

```math
r_t=\ln(1+R_t),\qquad R_t=e^{r_t}-1
```

#### Dividend-adjusted Return — 红利调整收益率

Total return including price changes and dividends. Let D<sub>t</sub> be the dividend paid during period t.

```math
R_t=\frac{P_t-P_{t-1}+D_t}{P_{t-1}}
```

```math
r_t=\ln(P_t+D_t)-\ln P_{t-1}
```

#### Excess Return — 超额收益率

Return above a reference asset, such as a risk-free asset. Let R<sub>0t</sub> and r<sub>0t</sub> denote its simple and log returns.

```math
Z_t=R_t-R_{0t},\qquad z_t=r_t-r_{0t}
```

---

### 2.2 Bond Returns and Prices — 债券收益和价格

A **bond（债券）** promises principal repayment at maturity and may pay periodic interest.

- **Zero-coupon bond（零息债券）:** No periodic interest payments.
- **Coupon bond（附息债券）:** Pays periodic interest and repays principal at maturity.

#### Notation — 符号

| Symbol | English | 中文 |
|---|---|---|
| F | Face (par) value | 面值 |
| P | Bond price | 债券价格 |
| α | Annual coupon rate | 年票面利率 |
| C | Coupon payment per period | 每期票息 |
| n | Years to maturity | 剩余到期年数 |
| m | Coupon payments per year | 每年付息次数 |
| k=nm | Remaining payment periods | 剩余付息期数 |
| y | Yield to maturity per payment period | 每期到期收益率 |
| d | Days to maturity | 剩余到期天数 |

#### Coupon Payment — 每期票息

```math
C=\frac{F\alpha}{m}
```

Example: F=100, α=6%, m=2⇒ C=3 every six months.

#### Current Yield — 当期收益率

Annual coupon income divided by current bond price.

```math
\text{Current Yield}=\frac{F\alpha}{P}
```

Example: F=100, P=90, α=5%⇒ 5/90=5.56%.

#### Yield to Maturity (YTM) — 到期收益率

The discount rate that equates the present value of all promised future cash flows to the bond price (IRR).

**A. Zero-coupon bond — 零息债券**

For annual discounting, where y is the annual yield:

```math
P=\frac{F}{(1+y)^n},\qquad y=\left(\frac{F}{P}\right)^{1/n}-1
```

**B. Coupon bond — 附息债券**

For k equally spaced payments, where C<sub>j</sub> is the coupon in period j and y is the periodic yield:

```math
P=\sum_{j=1}^{k}\frac{C_j}{(1+y)^j}+\frac{F}{(1+y)^k}
```

For a fixed coupon, C<sub>j</sub>=C=Fα/m:

```math
P=\frac{F\alpha}{my}\left[1-(1+y)^{-k}\right]+F(1+y)^{-k}
```

**Proof — 等比数列推导 (y ≠ 0)**

```math
\begin{aligned}
S&=\sum_{j=1}^{k}(1+y)^{-j}\\
(1+y)S-S&=1-(1+y)^{-k}\\
S&=\frac{1-(1+y)^{-k}}{y}\\
P&=\frac{F\alpha}{m}S+F(1+y)^{-k}
\end{aligned}
```

**Effective annual YTM — 实际年化到期收益率:**

```math
Y_{\text{annual}}=(1+y)^m-1
```

**C. Newton's Method — 牛顿法**

For coupon bonds, YTM is generally solved numerically. Define:

```math
f(y)=\frac{F\alpha}{my}[1-(1+y)^{-k}]+F(1+y)^{-k}-P
```

Find the root f(y)=0 using:

```math
y_{j+1}=y_j-\frac{f(y_j)}{f'(y_j)}
```

**D. Bond Price vs. Yield — 债券价格与收益率**

```math
\frac{\partial P}{\partial y}<0
```

Bond prices and yields move in opposite directions.

Example: F=100, α=5%, n=3, m=2. Nominal annual YTM =10% implies y=5%, P≈87.31 &lt; F (discount bond — 折价债券), and effective annual YTM =10.25%.

#### US Treasury Securities — 美国政府债券

| Type | 中文 | Maturity | Coupon |
|---|---|---|---|
| Treasury Bills (T-bills) | 短期国债 | Up to 1 year | Zero coupon |
| Treasury Notes (T-notes) | 中期国债 | 2–10 years | Semiannual |
| Treasury Bonds (T-bonds) | 长期国债 | 20–30 years | Semiannual |

**Discount Yield — 折现收益率:**

```math
Y_d=\frac{F-P}{F}\frac{360}{d}
```

**Effective Annual Yield — 实际年化收益率:**

```math
Y_e=\left(\frac{F}{P}\right)^{365.25/d}-1
```

| Property | Discount Yield | Effective Annual Yield |
|---|---|---|
| Base — 计算基准 | Face value F | Purchase price P |
| Day count — 计息基准 | 360 | 365.25 |
| Compounding — 复利 | No | Yes |

**Treasury Note Price Quotation — 中期国债报价**

Example: Face value 1,000, quote 95:08 (in 32nds of a percentage point).

```math
P=\frac{1000}{100}\left(95+\frac{8}{32}\right)=952.50
```

#### Key Comparison — 核心比较

| Feature | Coupon Rate（票面利率） | Current Yield（当期收益率） | YTM（到期收益率） |
|---|---|---|---|
| Basis — 基础 | Face value | Market price | All promised cash flows |
| Coupon income — 票息 | Yes | Yes | Yes |
| Capital gain/loss — 资本利得/损失 | No | No | Yes |
| Time value of money — 货币时间价值 | No | No | Yes |

**YTM is the internal rate of return (IRR) of a bond's promised cash flows.**

