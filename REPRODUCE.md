# Reproduce

Runner: scripts/hong-kong-law-caselaw/runner/hk_caselaw.py in the Lexifina repository. It runs a date search per year on the Legal Reference System (`search_result.jsp`, `txtselectopt3=5`, `txtSearch3=//YYYY`, databases JU and RV), reads each judgment's body page, converts the HTML to text, applies the exclusions and commits in ascending date order.
