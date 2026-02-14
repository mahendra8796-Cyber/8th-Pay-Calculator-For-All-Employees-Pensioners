# 8th Pay Commission Salary & Pension Calculator (2026) 🇮🇳

A lightweight, browser-based tool designed to help Central and State Government employees (including Gujarat Govt), Railway staff, and Pensioners estimate their projected salary and pension under the upcoming **8th Pay Commission**.

## 🚀 Key Features

*   **Side-by-Side Comparison:** Instantly compares **Current 7th CPC Salary** (with ~50-53% DA) against **Projected 8th CPC Salary** (with 0% DA reset).
*   **Flexible Fitment Factors:** Users can toggle between projected factors:
    *   **1.92** (Conservative/Grade Pay focus) [Source: Zee News]
    *   **2.57** (7th CPC Baseline)
    *   **2.86** (Union Demands/High Projection)
*   **Smart HRA Calculation:**
    *   **Old Rates:** 8%, 16%, 24% (Based on 7th CPC base)
    *   **Revised Rates:** 10%, 20%, 30% (Triggered when DA crosses 50%) [Source: Zee News]
*   **Pensioner Mode:** Removes allowance inputs (HRA/TPTA) and focuses on Basic Pension + DR vs. Revised Pension.
*   **Gujarat Govt Specifics:** Includes the revised **Medical Allowance of ₹1,000** as per Finance Dept GR dated 11-Oct-2022.
*   **Deduction Handling:** Supports **NPS** (Auto 10%) and **GPF** (Manual Input) calculations.

## 🧮 Calculation Logic

This calculator is based on reports and government circulars regarding pay structures:

1.  **Basic Pay Revision:** `Current Basic * Fitment Factor`.
2.  **Dearness Allowance (DA):**
    *   **7th CPC:** Calculated at ~53% of Basic Pay.
    *   **8th CPC:** Reset to 0% initially (merged into Basic Pay).
3.  **House Rent Allowance (HRA):**
    *   Class X Cities: 30% (New) vs 24% (Old)
    *   Class Y Cities: 20% (New) vs 16% (Old)
    *   Class Z Cities: 10% (New) vs 8% (Old)
4.  **Transport Allowance (TPTA):** Based on Level 9+ (₹7,200) or Standard (₹3,600) slabs.
5.  **Medical Allowance:** Fixed at **₹1,000** for Pensioners (specifically aligned with Gujarat Govt norms).

## 🛠️ Tech Stack

*   **HTML5:** Semantic structure.
*   **CSS3:** Responsive design with a clean, professional UI.
*   **JavaScript (Vanilla):** All calculations happen client-side (no backend required).
*   
