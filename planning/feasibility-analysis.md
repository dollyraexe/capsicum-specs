# Feasibility Analysis

TITLE: Development of an Android and Web-based offline-first community health record and referral-support tool using Flutter, React, and Supabase/PostgreSQL for Barangay Health Workers serving geographically isolated and disadvantaged areas in the Philippines.
TEAM: Fructose

## Items

```csv
# Base case (Conservative/Default): NPV at 10% is PHP -8140578; no cumulative payback or annual inflow-over-outflow year by Year 10.
# Best cash NPV: Conservative/Conventional Tech = PHP -6254549; no payback; partial-pay benchmarks omit unpaid salary value. Balanced (8%), Growth (14%), and Aggressive (20%) hires worsen NPV; all 12 tests stay negative. Rows use required Default.
# Revenue assumption is unvalidated: 1 RHU/NGO x 50 BHW seats x PHP100/month = PHP60000 in Year 1; 5% annual seat growth and no Year 0 sales.
# Staffing drives feasibility: 1-founder case NPV -4020075; adding Android Developer in Year 3 and Software Tester in Year 5 gives NPV -11455451.
# Other what-ifs: 25% slower adoption NPV -8246037; 20% lower price -8224945; one-year-later launch -8143872; none pay back by Year 10.
# Business logic lacks team size/role assignments; assume 2 founders (Business Lead, Technical Lead), honoraria Years 0-2, full salaries from Year 3, and no contracted developers.
# Supabase Pro starts at $25/month; PayMongo e-wallet fees are 2.23% for GCash and 1.79% for Maya before VAT; model 2.5% fees and 3% non-VAT percentage tax pending confirmation.
# Lean basis: use existing devices first, buy one shared refurbished laptop (replace in Years 4 and 8), use free tiers until launch, work remotely, and budget permits/payroll costs as estimates.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue,"1 RHU/NGO x 50 BHW seats x PHP100/month; 5% annual seat growth",60000,1,10,No,
Outflow,Personnel Services,Honoraria,"Two founders x PHP5000/month each; stop before salaries begin",120000,0,2,Yes,
Outflow,Labor and Wages,Labor and wages [salary item: list its Staff; leave Value per Year empty],"Two founders at full monthly rates from the STAFF list",,3,10,Yes,"Business Lead; Technical Lead"
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","SEC partnership setup and initial local permits; planning allowance",30000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual SEC and LGU permit renewals; varies by locality",15000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Assumed 3% non-VAT percentage tax on subscription receipts; confirm with accountant",1800,1,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 18% of full salaries for 13th month and employer contributions",259200,3,10,Yes,
Outflow,Equipment and Machinery,ICT equipment,"One shared refurbished development/test laptop",35000,0,0,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace one refurbished development/test laptop",35000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace one refurbished development/test laptop",35000,8,8,Yes,
Outflow,Professional Services,Legal,"Startup partnership and privacy-document review; no software development",18000,0,0,Yes,
Outflow,Operating Expenses,Others,"Supabase Pro, domain, and backup/usage allowance; paid from launch",24000,1,10,No,
Outflow,Operating Expenses,Advertising,"Facebook/TikTok/community-group promotion at PHP1000/month",12000,1,10,No,
Outflow,Training Expenses,Training,"Year 1 pilot training for 12 BHW/RHU users at PHP1000 each",12000,1,10,No,
Outflow,Professional Services,Others,"Annual bookkeeping and tax-filing support",12000,1,10,Yes,
Outflow,Communication Expenses,Telephone and mobile,"Two project SIMs at PHP300/month each",7200,0,10,Yes,
Outflow,Financial Expenses,Bank charges,"PayMongo e-wallet fees including VAT on fees; budget 2.5% of receipts",1500,1,10,No,
Outflow,Traveling Expenses,Local,"Four RHU visits per year at PHP1500 per visit",6000,1,10,No,
```
