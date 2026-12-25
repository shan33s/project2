# 班級：行銷二乙
# 姓名：沈鈺珊
# 學號：D1446789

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


# 函式 1：計算 CTR 與 CPA
def calc_metrics(impressions, clicks, cost, orders):
    ctr = None if impressions == 0 else clicks / impressions
    cpa = None if orders == 0 else cost / orders
    return ctr, cpa


# 函式 2：判斷投放建議
def decide(impressions, ctr, cpa, ctr_min=0.03, cpa_limit=100):
    if impressions == 0:
        return "尚無曝光"
    elif ctr >= ctr_min and cpa is not None and cpa <= cpa_limit:
        return "加碼"
    elif ctr >= ctr_min:
        return "觀察轉換"
    else:
        return "換素材"


# 輔助格式化函式（讓輸出更整潔，不影響核心邏輯）
def format_pct(val):
    return "NA" if val is None else f"{val * 100:.2f}%"


def format_money(val):
    return "NA" if val is None else f"{val:.2f}"


# 執行單組測試與印出報告的流程
def run_test(test_name, dataset, ctr_min, cpa_limit):
    print("=" * 50)
    print(f"【{test_name}】 CTR_MIN={ctr_min}, CPA_LIMIT={cpa_limit}")
    print("-" * 50)

    # 每次測試皆重新初始化名單、分類計數與加總變數
    scale_list = []
    counts = {
        "尚無曝光": 0,
        "加碼": 0,
        "觀察轉換": 0,
        "換素材": 0,
    }
    total_impressions = 0
    total_clicks = 0
    total_cost = 0
    total_orders = 0

    for ad in dataset:
        # 1. 清理廣告名稱（不改動原 ads 資料）
        clean_name = ad["campaign"].strip().lower()
        imp = ad["impressions"]
        clk = ad["clicks"]
        cost = ad["cost"]
        ord_cnt = ad["orders"]

        # 2. 呼叫兩個指定函式
        ctr, cpa = calc_metrics(imp, clk, cost, ord_cnt)
        action = decide(imp, ctr, cpa, ctr_min=ctr_min, cpa_limit=cpa_limit)

        # 3. 印出逐筆結果
        print(f"{clean_name}  CTR={format_pct(ctr)}  CPA={format_money(cpa)}  建議={action}")

        # 4. 更新統計、加碼名單與總數
        counts[action] += 1
        if action == "加碼":
            scale_list.append(clean_name)

        total_impressions += imp
        total_clicks += clk
        total_cost += cost
        total_orders += ord_cnt

    # 5. 計算整體指標（直接以總數計算，不平均各筆指標）
    overall_ctr, overall_cpa = calc_metrics(
        total_impressions, total_clicks, total_cost, total_orders
    )

    # 6. 印出整體摘要
    print("-" * 50)
    print("整體摘要：")
    print(f"廣告數：{len(dataset)}")
    print(
        f"分類筆數：尚無曝光={counts['尚無曝光']}, "
        f"加碼={counts['加碼']}, "
        f"觀察轉換={counts['觀察轉換']}, "
        f"換素材={counts['換素材']}"
    )
    print(f"加碼名單：{scale_list}")
    print(
        f"四項總數：總曝光={total_impressions}, "
        f"總點擊={total_clicks}, "
        f"總花費={total_cost}, "
        f"總訂單={total_orders}"
    )
    print(f"整體 CTR={format_pct(overall_ctr)}  整體 CPA={format_money(overall_cpa)}")
    print()


# 四組必要測試
【測試一】 CTR_MIN=0.03, CPA_LIMIT=100
--------------------------------------------------
a_search  CTR=3.00%  CPA=100.00  建議=加碼
b_social  CTR=2.00%  CPA=200.00  建議=換素材
c_video  CTR=NA  CPA=NA  建議=尚無曝光
d_email  CTR=4.00%  CPA=NA  建議=觀察轉換
e_retarget  CTR=4.00%  CPA=150.00  建議=觀察轉換
f_event  CTR=0.00%  CPA=NA  建議=換素材
--------------------------------------------------
整體摘要：
廣告數：6
分類筆數：尚無曝光=1, 加碼=1, 觀察轉換=2, 換素材=2
加碼名單：['a_search']
四項總數：總曝光=5500, 總點擊=130, 總花費=2300, 總訂單=15
整體 CTR=2.36%  整體 CPA=153.33

==================================================
【測試二】 CTR_MIN=0.04, CPA_LIMIT=100
--------------------------------------------------
a_search  CTR=3.00%  CPA=100.00  建議=換素材
b_social  CTR=2.00%  CPA=200.00  建議=換素材
c_video  CTR=NA  CPA=NA  建議=尚無曝光
d_email  CTR=4.00%  CPA=NA  建議=觀察轉換
e_retarget  CTR=4.00%  CPA=150.00  建議=觀察轉換
f_event  CTR=0.00%  CPA=NA  建議=換素材
--------------------------------------------------
整體摘要：
廣告數：6
分類筆數：尚無曝光=1, 加碼=0, 觀察轉換=2, 換素材=3
加碼名單：[]
四項總數：總曝光=5500, 總點擊=130, 總花費=2300, 總訂單=15
整體 CTR=2.36%  整體 CPA=153.33

==================================================
【測試三】 CTR_MIN=0.03, CPA_LIMIT=100
--------------------------------------------------
c_video  CTR=NA  CPA=NA  建議=尚無曝光
--------------------------------------------------
整體摘要：
廣告數：1
分類筆數：尚無曝光=1, 加碼=0, 觀察轉換=0, 換素材=0
加碼名單：[]
四項總數：總曝光=0, 總點擊=0, 總花費=0, 總訂單=0
整體 CTR=NA  整體 CPA=NA

==================================================
【測試四】 CTR_MIN=0.03, CPA_LIMIT=100
--------------------------------------------------
--------------------------------------------------
整體摘要：
廣告數：0
分類筆數：尚無曝光=0, 加碼=0, 觀察轉換=0, 換素材=0
加碼名單：[]
四項總數：總曝光=0, 總點擊=0, 總花費=0, 總訂單=0
整體 CTR=NA  整體 CPA=NA




短說明
零訂單的 CPA 為什麼不是 0？
CPA 為 cost / orders，訂單為 0 時代表無法計算的缺漏狀態，不是每單成本 0 元。若填為 0，會在門檻判斷或彙總分析時被誤判為極佳成本，因此應以 None 表示並顯示 NA。
測試二有哪些廣告的建議改變？
a_search 由「加碼」改為「換素材」。測試二將 CTR_MIN 從 0.03 提高到 0.04，a_search 的 CTR 為 3.00%（未達新門檻），即使 CPA 為 100.00 仍在上限內，也無法符合「加碼」或「觀察轉換」；其餘廣告建議不變。
