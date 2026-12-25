# 班級：行銷二乙
# 姓名：沈鈺珊
# 學號：Ｄ1446789

## 程式碼

```python
ads = [
    {"campaign": " A_Search ", "impressions": 1000,
     "clicks": 30, "cost": 600, "orders": 6},
    {"campaign": "B_Social", "impressions": 2000,
     "clicks": 40, "cost": 600, "orders": 3},
    {"campaign": "C_Video", "impressions": 0,
     "clicks": 0, "cost": 0, "orders": 0},
    {"campaign": "D_Email", "impressions": 500,
     "clicks": 20, "cost": 200, "orders": 0},
    {"campaign": "E_Retarget", "impressions": 1000,
     "clicks": 40, "cost": 900, "orders": 6},
    {"campaign": "F_Event", "impressions": 1000,
     "clicks": 0, "cost": 0, "orders": 0},
]

CTR_MIN = 0.03
CPA_LIMIT = 100


def calc_metrics(impressions, clicks, cost, orders):
    ctr = None if impressions == 0 else clicks / impressions
    cpa = None if orders == 0 else cost / orders
    return ctr, cpa


def decide(impressions, ctr, cpa, ctr_min=0.03, cpa_limit=100):
    if impressions == 0:
        return "尚無曝光"
    if ctr is not None and ctr >= ctr_min and cpa is not None and cpa <= cpa_limit:
        return "加碼"
    if ctr is not None and ctr >= ctr_min:
        return "觀察轉換"
    return "換素材"


def fmt_ctr(ctr):
    return "NA" if ctr is None else f"{ctr * 100:.2f}%"


def fmt_cpa(cpa):
    return "NA" if cpa is None else f"{cpa:.2f}"


def run_test(name, data, ctr_min, cpa_limit):
    scale_up = []
    counts = {"加碼": 0, "觀察轉換": 0, "換素材": 0, "尚無曝光": 0}
    total_imp = total_clk = total_cost = total_ord = 0

    print(f"=== {name} (CTR_MIN={ctr_min}, CPA_LIMIT={cpa_limit}) ===")
    for ad in data:
        clean_name = ad["campaign"].strip().lower()
        imp, clk, cost, ord_ = ad["impressions"], ad["clicks"], ad["cost"], ad["orders"]
        ctr, cpa = calc_metrics(imp, clk, cost, ord_)
        rec = decide(imp, ctr, cpa, ctr_min=ctr_min, cpa_limit=cpa_limit)

        print(f"{clean_name}  CTR={fmt_ctr(ctr)}  CPA={fmt_cpa(cpa)}  建議={rec}")
        counts[rec] += 1
        if rec == "加碼":
            scale_up.append(clean_name)

        total_imp += imp
        total_clk += clk
        total_cost += cost
        total_ord += ord_

    overall_ctr = None if total_imp == 0 else total_clk / total_imp
    overall_cpa = None if total_ord == 0 else total_cost / total_ord

    print(f"廣告數：{len(data)}")
    print(
        f"分類：加碼={counts['加碼']}、觀察轉換={counts['觀察轉換']}、"
        f"換素材={counts['換素材']}、尚無曝光={counts['尚無曝光']}"
    )
    print(f"加碼名單：{scale_up}")
    print(f"總數：曝光={total_imp}、點擊={total_clk}、花費={total_cost}、訂單={total_ord}")
    print(f"整體 CTR={fmt_ctr(overall_ctr)}  整體 CPA={fmt_cpa(overall_cpa)}\n")


run_test("測試一", ads, CTR_MIN, CPA_LIMIT)
run_test("測試二", ads, 0.04, CPA_LIMIT)
run_test("測試三", [ads[2]], 0.03, 100)
run_test("測試四", [], 0.03, 100)
