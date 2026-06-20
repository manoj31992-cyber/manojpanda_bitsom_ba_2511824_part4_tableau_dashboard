# Number Cheat Sheet — Use This to Check Your Tableau Charts

While building each chart in Tableau, compare what you see on screen to these pre-calculated numbers. If your chart shows something very different, you've likely dragged the wrong field or aggregation (e.g. SUM instead of AVERAGE) — fix it before moving on.

This file is just for YOUR reference. It is **not** one of the required submission files — keep it out of the repo, or it's fine to leave it in too (it won't hurt grading, but it isn't required).

## Overall KPIs
| Metric | Value |
|---|---|
| Total Sales | ₹217,017,652 |
| Total Profit | ₹33,306,313 |
| Overall Profit Margin | 15.35% |
| Total Orders | 4,200 |
| Average Order Value | ₹51,671 |
| Overall Return Rate | 4.55% |
| Average Delivery Days | 3.59 |

## By Region (sales descending)
| Region | Sales | Profit | Margin % | Return Rate % |
|---|---|---|---|---|
| South | ₹6.47 Cr | ₹0.999 Cr | 15.44% | 4.55% |
| North | ₹5.46 Cr | ₹0.831 Cr | 15.24% | 4.45% |
| West | ₹4.89 Cr | ₹0.740 Cr | 15.14% | 4.34% |
| East | ₹4.89 Cr | ₹0.760 Cr | 15.55% | 4.91% |

## By Category
| Category | Sales | Profit | Margin % |
|---|---|---|---|
| Technology | ₹15.39 Cr | ₹2.80 Cr | 18.22% |
| Furniture | ₹5.16 Cr | ₹0.356 Cr | 6.89% |
| Office Supplies | ₹1.15 Cr | ₹0.171 Cr | 14.85% |

## By Customer Segment
| Segment | Sales | Margin % | Return Rate % | Avg Rating |
|---|---|---|---|---|
| Home Office | ₹7.45 Cr | 15.51% | 5.67% | 4.06 |
| Consumer | ₹7.19 Cr | 15.34% | 3.91% | 4.05 |
| Corporate | ₹7.06 Cr | 15.18% | 4.00% | 4.07 |

## Discount Bucket vs Margin (for your scatter plot pattern)
| Discount Range | Margin % |
|---|---|
| 0% | 20.56% |
| 1–10% | 17.01% |
| 11–20% | 13.63% |
| 21–30% | 8.05% |
| 31%+ | -4.95% (loss) |

## Return Rate by Category
| Category | Return Rate % |
|---|---|
| Furniture | 7.67% |
| Office Supplies | 3.65% |
| Technology | 3.03% |

## By Shipping Mode
| Ship Mode | Avg Delivery Days | Return Rate % |
|---|---|---|
| First Class | 1.77 | 5.08% |
| Same Day | 0.40 | 2.49% |
| Second Class | 2.68 | 4.59% |
| Standard Class | 4.71 | 4.60% |

## The Big Pattern to Confirm
- 288 of 4,200 orders (6.86%) lose money
- 269 of those 288 (93%) are Furniture orders
- Loss-making orders average 27.27% discount; profitable orders average 12.74% discount

If your Discount vs Profit scatter plot shows a cluster of Furniture-colored points below the zero line at high discount %, you've built it correctly.
