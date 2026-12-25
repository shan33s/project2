# 班級：行銷二乙
# 姓名：沈鈺珊
# 學號：D1446789

完整程式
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
    """計算單筆廣告的 CTR 與 CPA；分母為 0 時回傳 None。"""
    ctr = None if impressions == 0 else clicks / impressions
    cpa = None if orders == 0 else cost / orders
    return ctr, cpa


def decide(impressions, ctr, cpa, ctr_min=0.03, cpa_limit=100):
    """依序判斷投放建議，每支廣告只回傳一種。"""
    if impressions == 0:
        return "尚無曝光"
    if ctr is not None and ctr >= ctr_min and cpa is not None and cpa <= cpa_limit:
        return "加碼"
    if ctr is not None and ctr >= ctr_min:
        return "觀察轉換"
    return "換素材"


def format_ctr(ctr):
    return "NA" if ctr is None else f"{ctr * 100:.2f}%"


def format_cpa(cpa):
    return "NA" if cpa is None else f"{cpa:.2f}"


def run_report(test_name, ad_list, ctr_min, cpa_limit):
    """執行單組測試並印出逐筆結果與整體摘要。"""
    scale_up_list = []
    counts = {
        "加碼": 0,
        "觀察轉換": 0,
        "換素材": 0,
        "尚無曝光": 0,
    }
    total_impressions = 0
    total_clicks = 0
    total_cost = 0
    total_orders = 0

    print(f"=== {test_name} (CTR_MIN={ctr_min}, CPA_LIMIT={cpa_limit}) ===")

    for ad in ad_list:
        clean_name = ad["campaign"].strip().lower()
        impressions = ad["impressions"]
        clicks = ad["clicks"]
        cost = ad["cost"]
        orders = ad["orders"]

        ctr, cpa = calc_metrics(impressions, clicks, cost, orders)
        advice = decide(impressions, ctr, cpa, ctr_min=ctr_min, cpa_limit=cpa_limit)

        print(
            f"{clean_name}  CTR={format_ctr(ctr)}  "
            f"CPA={format_cpa(cpa)}  建議={advice}"
        )

        counts[advice] += 1
        if advice == "加碼":
            scale_up_list.append(clean_name)

        total_impressions += impressions
        total_clicks += clicks
        total_cost += cost
        total_orders += orders

    overall_ctr = (
        None if total_impressions == 0 else total_clicks / total_impressions
    )
    overall_cpa = None if total_orders == 0 else total_cost / total_orders

    print("--- 整體摘要 ---")
    print(f"廣告數：{len(ad_list)}")
    print(
        "分類筆數："
        f"加碼={counts['加碼']}、"
        f"觀察轉換={counts['觀察轉換']}、"
        f"換素材={counts['換素材']}、"
        f"尚無曝光={counts['尚無曝光']}"
    )
    print(f"加碼名單：{scale_up_list}")
    print(
        "總數："
        f"曝光={total_impressions}、"
        f"點擊={total_clicks}、"
        f"花費={total_cost}、"
        f"訂單={total_orders}"
    )
    print(
        f"整體 CTR={format_ctr(overall_ctr)}  "
        f"整體 CPA={format_cpa(overall_cpa)}"
    )
    print()


# 四組必要測試
run_report("測試一", ads, CTR_MIN, CPA_LIMIT)
run_report("測試二", ads, 0.04, CPA_LIMIT)
run_report("測試三", [ads[2]], 0.03, 100)
run_report("測試四", [], 0.03, 100)

=== 測試一 (CTR_MIN=0.03, CPA_LIMIT=100) ===
a_search  CTR=3.00%  CPA=100.00  建議=加碼
b_social  CTR=2.00%  CPA=200.00  建議=換素材
c_video  CTR=NA  CPA=NA  建議=尚無曝光
d_email  CTR=4.00%  CPA=NA  建議=觀察轉換
e_retarget  CTR=4.00%  CPA=150.00  建議=觀察轉換
f_event  CTR=0.00%  CPA=NA  建議=換素材
--- 整體摘要 ---
廣告數：6
分類筆數：加碼=1、觀察轉換=2、換素材=2、尚無曝光=1
加碼名單：['a_search']
總數：曝光=5500、點擊=130、花費=2300、訂單=15
整體 CTR=2.36%  整體 CPA=153.33

=== 測試二 (CTR_MIN=0.04, CPA_LIMIT=100) ===
a_search  CTR=3.00%  CPA=100.00  建議=換素材
b_social  CTR=2.00%  CPA=200.00  建議=換素材
c_video  CTR=NA  CPA=NA  建議=尚無曝光
d_email  CTR=4.00%  CPA=NA  建議=觀察轉換
e_retarget  CTR=4.00%  CPA=150.00  建議=觀察轉換
f_event  CTR=0.00%  CPA=NA  建議=換素材
--- 整體摘要 ---
廣告數：6
分類筆數：加碼=0、觀察轉換=2、換素材=3、尚無曝光=1
加碼名單：[]
總數：曝光=5500、點擊=130、花費=2300、訂單=15
整體 CTR=2.36%  整體 CPA=153.33

=== 測試三 (CTR_MIN=0.03, CPA_LIMIT=100) ===
c_video  CTR=NA  CPA=NA  建議=尚無曝光
--- 整體摘要 ---
廣告數：1
分類筆數：加碼=0、觀察轉換=0、換素材=0、尚無曝光=1
加碼名單：[]
總數：曝光=0、點擊=0、花費=0、訂單=0
整體 CTR=NA  整體 CPA=NA

=== 測試四 (CTR_MIN=0.03, CPA_LIMIT=100) ===
--- 整體摘要 ---
廣告數：0
分類筆數：加碼=0、觀察轉換=0、換素材=0、尚無曝光=0
加碼名單：[]
總數：曝光=0、點擊=0、花費=0、訂單=0
整體 CTR=NA  整體 CPA=NA



短說明
零訂單的 CPA 為什麼不是 0？
CPA 為 cost / orders，訂單為 0 時代表無法計算的缺漏狀態，不是每單成本 0 元。若填為 0，會在門檻判斷或彙總分析時被誤判為極佳成本，因此應以 None 表示並顯示 NA。
測試二有哪些廣告的建議改變？
a_search 由「加碼」改為「換素材」。測試二將 CTR_MIN 從 0.03 提高到 0.04，a_search 的 CTR 為 3.00%（未達新門檻），即使 CPA 為 100.00 仍在上限內，也無法符合「加碼」或「觀察轉換」；其餘廣告建議不變。
