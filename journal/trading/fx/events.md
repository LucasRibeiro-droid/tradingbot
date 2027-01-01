# Events (CRT on OANDA: gold, NAS100)

| UTC | What | Impact | Action |
|---|---|---|---|
| 2026-10-28 15:19 | session start (practice): NAV 100000.0000 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-28 15:33 | session start (practice): NAV 100000.0000 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-28 16:45 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-10-28T16%3A40%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-10-28 19:30 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-10-28T19%3A25%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-10-28 20:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-10-28T19%3A55%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-10-28 21:00 | market closed and nothing open: session end |  |  |
| 2026-10-29 00:07 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-29 05:52 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-10-29 05:53 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-29 11:38 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-10-29 11:39 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-29 13:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-10-29T12%3A55%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-10-29 17:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-10-29T16%3A55%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-10-29 17:25 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-10-29 17:26 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-29 21:00 | market closed and nothing open: session end |  |  |
| 2026-10-29 22:00 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-30 03:46 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-10-30 03:46 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-30 09:32 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-10-30 09:32 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-30 15:18 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-10-30 15:19 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-10-30 21:00 | market closed and nothing open: session end |  |  |
| 2026-11-02 00:03 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-02 05:49 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-02 05:49 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-02 07:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-02 11:35 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-02 11:36 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-02 13:25 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-11-02T13%3A20%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-02 16:00 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-11-02T15%3A55%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-02 17:21 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-02 17:22 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-02 21:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-02 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-03 03:47 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-03 09:33 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-03 09:33 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-03 15:19 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-03 15:20 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-03 21:05 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-03 21:07 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-03 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-03 23:40 | session start (practice): NAV 100000.0441 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-04 05:25 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-04 05:26 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-04 11:12 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-04 11:13 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-04 16:58 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-04 17:00 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-04 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-04 23:51 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-05 05:37 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-05 05:38 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-05 11:23 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-05 11:24 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-05 14:30 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-05 15:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-05T14%3A55%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-05 15:25 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-05 16:10 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-05 17:10 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-05 17:11 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-05 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-06 01:00 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-06 01:20 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-06T01%3A15%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 05:25 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 05:50 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 06:45 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-06 06:46 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-06 10:05 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 12:32 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-06 12:32 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-06 12:40 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 13:40 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-06T13%3A35%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 13:45 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 17:05 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 18:10 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-06 18:18 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-06 18:19 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-06 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-09 00:20 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-09 06:06 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-09 06:07 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-09 11:52 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-09 11:53 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-09 17:39 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-09 17:39 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-09 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-10 00:40 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-10 06:26 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-10 06:26 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-10 12:12 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-10 12:13 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-10 16:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-10 17:58 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-10 17:59 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-10 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-11 01:28 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-11 07:14 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-11 07:15 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-11 13:00 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-11 13:01 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-11 18:47 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-11 18:47 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-11 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-12 03:21 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-12 09:06 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-12 09:07 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-12 10:10 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-11-12T10%3A05%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-12 14:53 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-12 14:53 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-12 20:39 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-12 20:40 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-12 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-13 00:17 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-13 06:02 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-13 06:03 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-13 11:49 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-13 11:49 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-13 17:35 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-13 17:36 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-13 18:55 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-13T18%3A50%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-13 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-16 02:23 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-16 02:45 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 02:50 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 04:15 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 06:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-16T05%3A55%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 06:25 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 08:08 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-16 08:09 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-16 10:10 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-16T10%3A05%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 13:55 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-16 13:55 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-16 14:15 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-16T14%3A10%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 15:25 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-16T15%3A20%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 17:05 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-16T17%3A00%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 17:45 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 19:25 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-16T19%3A20%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 19:41 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-16 19:42 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-16 21:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 21:45 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-16 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-17 02:54 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-17 06:25 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-17T06%3A20%3A00.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-17 08:39 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-17 08:40 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-17 14:26 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-17 14:26 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-17 20:12 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-17 20:13 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-17 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-18 02:00 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-18 06:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-18T05%3A55%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-18 07:46 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-18 07:46 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-18 13:32 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-18 13:33 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-18 14:20 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-11-18T14%3A15%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-18 19:18 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-18 19:19 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-18 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-19 00:51 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-19 06:36 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-19 06:37 | session start (practice): NAV 100032.5529 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-19 12:23 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-19 12:23 | session start (practice): NAV 100018.0051 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-19 18:09 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-19 18:10 | session start (practice): NAV 100018.0051 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-19 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-19 23:40 | session start (practice): NAV 100018.0051 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-20 05:25 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-20 05:26 | session start (practice): NAV 100018.0051 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-20 11:12 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-20 11:12 | session start (practice): NAV 100018.0051 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-20 16:58 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-20 16:59 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-20 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-23 00:36 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-23 06:21 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-23 06:22 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-23 09:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-23 12:08 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-23 12:08 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-23 17:54 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-23 17:55 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-23 19:25 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-11-23T19%3A20%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-11-23 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-24 04:47 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-24 10:32 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-24 10:33 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-24 16:19 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-24 16:19 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-24 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-24 23:58 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-25 05:44 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-25 05:45 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-25 11:30 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-25 11:31 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-25 17:17 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-25 17:18 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-25 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-26 01:45 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-26 07:31 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-26 07:31 | session start (practice): NAV 100000.3971 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-26 13:17 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-26 13:18 | session start (practice): NAV 100010.7824 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-26 19:03 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-26 19:05 | session start (practice): NAV 100004.1206 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-26 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-27 02:23 | session start (practice): NAV 100004.1206 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-27 08:09 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-27 08:10 | session start (practice): NAV 100004.1206 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-27 13:55 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-27 13:56 | session start (practice): NAV 100004.1206 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-27 19:41 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-27 19:42 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-27 22:00 | market closed and nothing open: session end |  |  |
| 2026-11-30 02:56 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-30 04:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-11-30 08:42 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-30 08:42 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-30 14:28 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-30 14:29 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-30 20:14 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-11-30 20:16 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-11-30 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-01 03:23 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-01 09:08 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-01 09:09 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-01 14:55 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-01 14:55 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-01 20:41 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-01 20:42 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-01 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-02 17:02 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-02 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-03 18:47 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-03 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-04 09:51 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-04 15:37 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-04 15:37 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-04 21:23 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-04 21:24 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-04 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-07 02:57 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-07 03:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-10-23T03%3A00%3A20.000000000Z&count=5000: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-12-07 08:42 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-07 08:43 | session start (practice): NAV 100007.0365 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-07 14:29 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-07 14:29 | session start (practice): NAV 99994.7995 GBP, 1 trade(s) open in the state |  |  |
| 2026-12-07 20:15 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-07 20:16 | session start (practice): NAV 100018.3289 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-07 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-08 02:34 | session start (practice): NAV 100018.3289 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-08 08:19 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-08 08:20 | session start (practice): NAV 100018.3289 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-08 09:40 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-12-08T09%3A35%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-12-08 14:06 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-08 14:07 | session start (practice): NAV 100018.3289 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-08 19:52 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-08 19:54 | session start (practice): NAV 100015.1155 GBP, 1 trade(s) open in the state |  |  |
| 2026-12-08 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-09 00:18 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-09 06:04 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-09 06:05 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-09 11:50 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-09 11:51 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-09 17:37 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-09 17:38 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-09 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-10 01:59 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-10 07:44 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-10 07:45 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-10 13:31 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-10 13:31 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-10 19:17 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-10 19:18 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-10 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-11 08:13 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-11 13:58 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-11 13:59 | session start (practice): NAV 100012.7900 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-11 14:00 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-10-27T14%3A00%3A40.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-12-11 19:45 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-11 19:47 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-11 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-14 02:16 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-14 08:02 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-14 08:03 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-14 13:48 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-14 13:49 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-14 19:35 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-14 19:36 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-14 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-15 13:35 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-15 15:00 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-12-15T14%3A55%3A00.000000000Z&count=5000: HTTP 504: error code: 504
 | this minute skipped | retry next minute |
| 2026-12-15 19:21 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-15 19:22 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-15 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-16 06:47 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-16 12:32 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-16 12:33 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-16 17:41 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-16 23:34 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-17 05:20 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-17 05:21 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-17 11:06 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-17 11:07 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-17 16:53 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-17 16:53 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-17 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-18 00:02 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-18 05:48 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-18 05:49 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-18 11:34 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-18 11:35 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-18 17:20 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-18 17:21 | session start (practice): NAV 99977.1502 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-18 20:53 | session start (practice): NAV 99963.9898 GBP, 1 trade(s) open in the state |  |  |
| 2026-12-18 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-21 01:25 | session start (practice): NAV 99963.9898 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-21 02:10 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-21 07:10 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-21 07:11 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-21 10:55 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-21 11:25 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-21 12:57 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-21 12:58 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-21 18:43 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-21 18:44 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-21 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-21 23:34 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-22 05:19 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-22 05:20 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-22 11:06 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-22 11:07 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-22 16:52 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-22 16:53 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-22 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-22 23:24 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-23 05:10 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-23 05:10 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-23 10:56 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-23 10:57 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-23 16:42 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-23 16:43 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-23 19:00 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-23 21:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-12-23T20%3A55%3A00.000000000Z&count=5000: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-23 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-24 02:34 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-24 03:00 | error in the cycle: GET /v3/instruments/XAU_USD/candles?granularity=M5&price=M&from=2026-12-24T02%3A55%3A00.000000000Z&count=5000: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-24 08:20 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-24 08:21 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-24 14:07 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-24 14:07 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-24 19:53 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-24 19:54 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-24 21:30 | error in the cycle: GET /v3/accounts/101-004-40823841-001/pricing?instruments=XAU_USD%2CNAS100_USD%2CGBP_USD: HTTP 401: {"errorMessage":"Insufficient authorization to perform request."} | this minute skipped | retry next minute |
| 2026-12-24 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-25 01:48 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-25 07:33 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-25 07:34 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-25 13:20 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-25 13:21 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-25 19:07 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-25 19:07 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-25 20:00 | error in the cycle: GET /v3/instruments/NAS100_USD/candles?granularity=M5&price=M&from=2026-12-24T18%3A10%3A00.000000000Z&count=5000: HTTP 520: error code: 520
 | this minute skipped | retry next minute |
| 2026-12-25 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-28 01:26 | session start (practice): NAV 99954.4600 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-28 07:12 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-28 07:13 | session start (practice): NAV 99976.2998 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-28 12:58 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-28 12:59 | session start (practice): NAV 99976.2998 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-28 18:45 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-28 18:46 | session start (practice): NAV 99976.2998 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-28 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-29 02:32 | session start (practice): NAV 99976.2998 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-29 08:18 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-29 08:19 | session start (practice): NAV 99976.2998 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-29 14:04 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-29 14:05 | session start (practice): NAV 99976.2998 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-29 19:51 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-29 19:52 | session start (practice): NAV 99960.8870 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-29 22:56 | session start (practice): NAV 99960.8870 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-29 22:56 | market closed and nothing open: session end |  |  |
| 2026-12-30 03:13 | session start (practice): NAV 99960.8870 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-30 08:59 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-30 09:00 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-30 14:45 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-30 14:46 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-30 20:32 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-30 20:33 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-30 22:00 | market closed and nothing open: session end |  |  |
| 2026-12-30 23:33 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-31 05:19 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-31 05:19 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-31 11:05 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-31 11:06 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-31 16:51 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2026-12-31 16:52 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2026-12-31 22:00 | market closed and nothing open: session end |  |  |
| 2027-01-01 00:51 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2027-01-01 06:36 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2027-01-01 06:37 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2027-01-01 12:23 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2027-01-01 12:23 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2027-01-01 18:09 | session hand-off (runner time limit) | orders and trades stay protected at OANDA | next run resumes |
| 2027-01-01 18:10 | session start (practice): NAV 99980.6711 GBP, 0 trade(s) open in the state |  |  |
| 2027-01-01 22:00 | market closed and nothing open: session end |  |  |
