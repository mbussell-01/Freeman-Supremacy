# Notre Dame Football Statistics per Coaching Era


For this project, I am looking at Notre Dame Football statistics from 2018 to 2026. More specifically, I am looking at the difference between the last 5 years of the Brian Kelly era and the first 5 years of the Marcus Freeman era. I want to see if statistics back up the opinions on the Freeman Era being more elite than the Kelly Era. (Obviously we know Freeman is the better choice) 

First, I will scrape the data fom ESPN's website using Playwright, Pandas, and StringIO. This assists me in scraping 10 years worth of data in one go. From there, the scraped data will be saved into four separate CSV files. These files will focus on passing, rushing, receiving, and defense. 

``` python
import pandas as pd
from io import StringIO
from playwright.async_api import async_playwright

playwright = await async_playwright().start()
browser = await playwright.chromium.launch(headless=False)
page = await browser.new_page()

base_url = "https://espn.com"
passing_list = []
rushing_list = []
receiving_list = []
defense_list = []

for year in range(2018, 2027):
    era = "Brian Kelly" if year <= 2021 else "Marcus Freeman"
    url = base_url if year == 2026 else f"{base_url}/season/{year}"
    await page.goto(url, wait_until="domcontentloaded")
    await page.wait_for_timeout(5000)

    html = await page.content()
    tables = pd.read_html(StringIO(html))

    pass_names = tables[0].copy()
    pass_stats = tables[1].copy()
    pass_names.columns = ["Name"]
    pass_df = pd.concat([pass_names, pass_stats], axis=1)
    pass_df = pass_df[pass_df["Name"] != "Total"]
    pass_df["Season"] = year
    pass_df["Era"] = era
    passing_list.append(pass_df)

    rush_names = tables[2].copy()
    rush_stats = tables[3].copy()
    rush_names.columns = ["Name"]
    rush_df = pd.concat([rush_names, rush_stats], axis=1)
    rush_df = rush_df[rush_df["Name"] != "Total"]
    rush_df["Season"] = year
    rush_df["Era"] = era
    rushing_list.append(rush_df)

    rec_names = tables[4].copy()
    rec_stats = tables[5].copy()
    rec_names.columns = ["Name"]
    rec_df = pd.concat([rec_names, rec_stats], axis=1)
    rec_df = rec_df[rec_df["Name"] != "Total"]
    rec_df["Season"] = year
    rec_df["Era"] = era
    receiving_list.append(rec_df)

    def_names = tables[8].copy()
    def_stats = tables[9].copy()
    def_names.columns = ["Name"]
    def_stats.columns = def_stats.columns.get_level_values(-1)
    def_df = pd.concat([def_names, def_stats], axis=1)
    def_df = def_df[def_df["Name"] != "Total"]
    def_df["Season"] = year
    def_df["Era"] = era
    defense_list.append(def_df)

await browser.close()
await playwright.stop()

passing = pd.concat(passing_list, ignore_index=True)
rushing = pd.concat(rushing_list, ignore_index=True)
receiving = pd.concat(receiving_list, ignore_index=True)
defense = pd.concat(defense_list, ignore_index=True)

passing.to_csv("espn_nd_passing_2018_2026.csv", index=False)
rushing.to_csv("espn_nd_rushing_2018_2026.csv", index=False)
receiving.to_csv("espn_nd_receiving_2018_2026.csv", index=False)
defense.to_csv("espn_nd_defense_2018_2026.csv", index=False)
```

Next, my goal is to split the scraped data from the four CSV files I saved into the last 5 years of the Brian Kelly era and the first 5 years of the Marcus Freeman era. 


First, I will organize the passing statistics from the scraped files and split them up based on coaching eras. 

``` python
import pandas as pd
passing = pd.read_csv("espn_nd_passing_2018_2026.csv")
passing["Position"] = passing["Name"].str.extract(r'\s+([A-Z]{1,4})$')
passing["Player"] = passing["Name"].str.replace(r'\s+[A-Z]{1,4}$', '', regex=True).str.strip()

passing_kelly = passing[passing["Era"] == "Brian Kelly"]
passing_freeman = passing[passing["Era"] == "Marcus Freeman"]

passing_kelly.to_csv("nd_passing_kelly_2018_2021.csv", index=False)
passing_freeman.to_csv("nd_passing_freeman_2022_2026.csv", index=False)

print("Kelly Passing:", passing_kelly["Season"].unique())
print("Freeman Passing:", passing_freeman["Season"].unique())
```

    Kelly Passing: [2018 2019 2020 2021]
    Freeman Passing: [2022 2023 2024 2025 2026]

Next, I will split the CSV file that was on rushing data to match each
era of coaching.

``` python
rushing = pd.read_csv("espn_nd_rushing_2018_2026.csv")
rushing["Position"] = rushing["Name"].str.extract(r'\s+([A-Z]{1,4})$')
rushing["Player"] = rushing["Name"].str.replace(r'\s+[A-Z]{1,4}$', '', regex=True).str.strip()

rushing_kelly = rushing[rushing["Era"] == "Brian Kelly"]
rushing_freeman = rushing[rushing["Era"] == "Marcus Freeman"]

rushing_kelly.to_csv("nd_rushing_kelly_2018_2021.csv", index=False)
rushing_freeman.to_csv("nd_rushing_freeman_2022_2026.csv", index=False)

print("Kelly Rushing:", rushing_kelly["Season"].unique())
print("Freeman Rushing:", rushing_freeman["Season"].unique())
```

    Kelly Rushing: [2018 2019 2020 2021]
    Freeman Rushing: [2022 2023 2024 2025 2026]

Then, I will split the receiving data from both eras to fit in with the
data from Brian Kelly’s last 5 years and Marcus Freeman’s first 5 years.

``` python
receiving = pd.read_csv("espn_nd_receiving_2018_2026.csv")
receiving["Position"] = receiving["Name"].str.extract(r'\s+([A-Z]{1,4})$')
receiving["Player"] = receiving["Name"].str.replace(r'\s+[A-Z]{1,4}$', '', regex=True).str.strip()

receiving_kelly = receiving[receiving["Era"] == "Brian Kelly"]
receiving_freeman = receiving[receiving["Era"] == "Marcus Freeman"]

receiving_kelly.to_csv("nd_receiving_kelly_2018_2021.csv", index=False)
receiving_freeman.to_csv("nd_receiving_freeman_2022_2026.csv", index=False)

print("Kelly Receiving:", receiving_kelly["Season"].unique())
print("Freeman Receiving:", receiving_freeman["Season"].unique())
```

    Kelly Receiving: [2018 2019 2020 2021]
    Freeman Receiving: [2022 2023 2024 2025 2026]

Finally, I will import and split up the defense data for the Brian Kelly
era and the Marcus Freeman era.

``` python
defense = pd.read_csv("espn_nd_defense_2018_2026.csv")

name_cols = ["Te'von Coney LB", "Drew White LB", "Kyle Hamilton S", "JD Bertrand LB", "Jack Kiser LB", "Drayk Bowen LB", "Luke Talich S"]
defense["Name"] = defense[name_cols].bfill(axis=1).iloc[:, 0]
defense = defense[["Name", "SOLO", "AST", "TOT", "SACK", "SCKYDS", "PD", "INT", "YDS", "LNG", "TD", "FF", "FR", "FTD", "Season", "Era"]]
defense = defense[defense["Name"] != "Total"]

defense["Position"] = defense["Name"].str.extract(r'\s+([A-Z]{1,4})$')
defense["Player"] = defense["Name"].str.replace(r'\s+[A-Z]{1,4}$', '', regex=True).str.strip()

defense_kelly = defense[defense["Era"] == "Brian Kelly"]
defense_freeman = defense[defense["Era"] == "Marcus Freeman"]

defense_kelly.to_csv("nd_defense_kelly_2018_2021.csv", index=False)
defense_freeman.to_csv("nd_defense_freeman_2022_2026.csv", index=False)

print("Kelly Defense:", defense_kelly["Season"].unique())
print("Freeman Defense:", defense_freeman["Season"].unique())
```

    Kelly Defense: [2018 2019 2020 2021]
    Freeman Defense: [2022 2023 2024 2025 2026]

or the defense, receiving, rushing, and passing, I split the data up from the scrape CSV files to match each era of the coaches I am looking at

I created four new files of defense, receiving, rusing and passing to be based on the last 5 years of the Brian Kelly era. 

I also created 4 new files of defense, receiving, rushing, and passing to be based on the first 5 years of the Marcus Freeman era. 

I did this so that I can easily access each data based upon the coach at that time. 


Loading in this information so that I can use it for the rest of the project


1.  Rushing Efficiency To grasp a better idea of which coach was better,
    the first thing I want to look at is the rushing efficiency.

First, I am comparing the seasons and the era of total carries, total
rush yards, total touchdown, and yard per carry.

``` python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

rushing_kelly = pd.read_csv("nd_rushing_kelly_2018_2021.csv")
rushing_freeman = pd.read_csv("nd_rushing_freeman_2022_2026.csv")

rushing_all = pd.concat([rushing_kelly, rushing_freeman], ignore_index=True)

rush_season = rushing_all.groupby(["Season", "Era"])[["CAR", "YDS", "TD"]].sum().reset_index()
rush_season["Yards_Per_Carry"] = (rush_season["YDS"] / rush_season["CAR"]).round(2)

print(rush_season)
print(rush_season.groupby("Era")[["CAR", "YDS", "TD", "Yards_Per_Carry"]].mean().round(2))
```

       Season             Era  CAR   YDS  TD  Yards_Per_Carry
    0    2018     Brian Kelly  513  2432  27             4.74
    1    2019     Brian Kelly  461  2350  20             5.10
    2    2020     Brian Kelly  497  2551  33             5.13
    3    2021     Brian Kelly  442  1888  23             4.27
    4    2022  Marcus Freeman  519  2479  25             4.78
    5    2023  Marcus Freeman  449  2426  28             5.40
    6    2024  Marcus Freeman  555  3235  45             5.83
    7    2025  Marcus Freeman  409  2472  38             6.04
    8    2026  Marcus Freeman  383  2025  25             5.29
                       CAR      YDS     TD  Yards_Per_Carry
    Era                                                    
    Brian Kelly     478.25  2305.25  25.75             4.81
    Marcus Freeman  463.00  2527.40  32.20             5.47

Next, I am plotting this data to get a rough idea at what each season
looked like as far as the total rushing yards per carry.

``` python
plt.figure(figsize=(10, 4))
sns.barplot(data=rush_season, x="Season", y="Yards_Per_Carry", hue="Era", dodge=False)
plt.title("Notre Dame Rushing Yards Per Carry by Season (2018-2026)")
plt.ylabel("Yards Per Carry")
plt.ylim(0, 6.5)
plt.show()
```

![](readme_files/figure-commonmark/cell-8-output-1.png)

When looking at the bar chart that results from this data, it is clear
that during the Freeman era, the team was more efficient when it came to
yards per carry. 2025 stands out from the rest, as the team averaged
6.04 yards per carry.

Finally, I want to look and see who were the top 5 rushers during each
coaches era.

``` python
kelly_top_rushers = rushing_kelly.groupby("Player")[["CAR", "YDS", "TD"]].sum().sort_values("YDS", ascending=False).head(5)
freeman_top_rushers = rushing_freeman.groupby("Player")[["CAR", "YDS", "TD"]].sum().sort_values("YDS", ascending=False).head(5)

print("Brian Kelly Era Top 5 Rushers:")
print(kelly_top_rushers)

print("\nMarcus Freeman Era Top 5 Rushers:")
print(freeman_top_rushers)
```

    Brian Kelly Era Top 5 Rushers:
                     CAR   YDS  TD
    Player                        
    Kyren Williams   419  2153  27
    Ian Book         323  1311  17
    Tony Jones Jr.   227  1249   9
    Dexter Williams  158   995  12
    Chris Tyree      129   718   5

    Marcus Freeman Era Top 5 Rushers:
                    CAR   YDS  TD
    Player                       
    Jeremiyah Love  433  2882  36
    Audric Estime   366  2261  29
    Jadarian Price  280  1692  21
    Riley Leonard   184   906  17
    Logan Diggs     165   820   4

The best rusher in the Brian Kelly era was Kyren Williams. Williams
average 419 carries, 2,153 total yards of rushing, and 27 touchdowns
total.

Meanwhile, the top rusher in the Marcus Freeman era was Jeremiyah Love.
Love averaged 433 carries, 2,882 total rushing yards, and 36 total
touchdowns.

In this data alone, there is a vast difference between which era clearly
was more efficient in the run game.

2.  Quarterback Passing Efficiency

First, I am going to look at the Quarterback efficiency and how well the
Quqarterbacks passed the football

``` python
passing_kelly = pd.read_csv("nd_passing_kelly_2018_2021.csv")
passing_freeman = pd.read_csv("nd_passing_freeman_2022_2026.csv")

passing_all = pd.concat([passing_kelly, passing_freeman], ignore_index=True)

pass_season = passing_all.groupby(["Season", "Era"])[["CMP", "ATT", "YDS", "TD", "INT", "SACK"]].sum().reset_index()
pass_season["Completion_Pct"] = (pass_season["CMP"] / pass_season["ATT"] * 100).round(1)
pass_season["Yards_Per_Attempt"] = (pass_season["YDS"] / pass_season["ATT"]).round(2)

print(pass_season)
print(pass_season.groupby("Era")[["ATT", "YDS", "TD", "INT", "SACK", "Completion_Pct", "Yards_Per_Attempt"]].mean().round(2))
```

       Season             Era  CMP  ATT   YDS  TD  INT  SACK  Completion_Pct  \
    0    2018     Brian Kelly  268  418  3347  23   13    24            64.1   
    1    2019     Brian Kelly  253  416  3278  37    6    16            60.8   
    2    2020     Brian Kelly  231  359  2849  15    3    25            64.3   
    3    2021     Brian Kelly  289  450  3672  30   10    35            64.2   
    4    2022  Marcus Freeman  211  338  2692  25   11    21            62.4   
    5    2023  Marcus Freeman  227  347  3205  31    9    16            65.4   
    6    2024  Marcus Freeman  296  442  3170  24    8    25            67.0   
    7    2025  Marcus Freeman  217  321  3061  25    6    12            67.6   
    8    2026  Marcus Freeman  234  347  2909  25    3     4            67.4   

       Yards_Per_Attempt  
    0               8.01  
    1               7.88  
    2               7.94  
    3               8.16  
    4               7.96  
    5               9.24  
    6               7.17  
    7               9.54  
    8               8.38  
                       ATT     YDS     TD  INT  SACK  Completion_Pct  \
    Era                                                                
    Brian Kelly     410.75  3286.5  26.25  8.0  25.0           63.35   
    Marcus Freeman  359.00  3007.4  26.00  7.4  15.6           65.96   

                    Yards_Per_Attempt  
    Era                                
    Brian Kelly                  8.00  
    Marcus Freeman               8.46  

Next, I am looking at the yards per attempted pass and how many sacks
each quarterback took allowed per season of coaching. I also am going to
plot this data on a bar chart to get a better visual understanding of
the data at hand.

``` python
plt.figure(figsize=(10, 4))
sns.barplot(data=pass_season, x="Season", y="Yards_Per_Attempt", hue="Era", dodge=False)
plt.title("Notre Dame Passing Yards Per Attempt by Season (2018-2026)")
plt.ylabel("Yards Per Attempt")
plt.ylim(0, 11)
plt.show()

plt.figure(figsize=(10, 4))
sns.barplot(data=pass_season, x="Season", y="SACK", hue="Era", dodge=False)
plt.title("Notre Dame Sacks Allowed by Season (2018-2026)")
plt.ylabel("Total Sacks")
plt.ylim(0, 40)
plt.show()
```

![](readme_files/figure-commonmark/cell-11-output-1.png)

![](readme_files/figure-commonmark/cell-11-output-2.png)

Finally, I want to look at the quarterbacks from each season of the
Brian Kelly era and the Marcus Freeman era

``` python
starters = passing_all[passing_all["ATT"] >= 100]
print(starters[["Season", "Era", "Player", "CMP", "ATT", "CMP%", "YDS", "TD", "INT", "SACK", "RTG"]])
```

        Season             Era           Player  CMP  ATT  CMP%   YDS  TD  INT  \
    0     2018     Brian Kelly         Ian Book  214  314  68.2  2628  19    7   
    1     2018     Brian Kelly  Brandon Wimbush   54  102  52.9   719   4    6   
    3     2019     Brian Kelly         Ian Book  240  399  60.2  3034  34    6   
    6     2020     Brian Kelly         Ian Book  228  353  64.6  2830  15    3   
    9     2021     Brian Kelly        Jack Coan  253  385  65.7  3150  25    7   
    12    2022  Marcus Freeman        Drew Pyne  164  254  64.6  2021  22    6   
    15    2023  Marcus Freeman      Sam Hartman  191  301  63.5  2689  24    8   
    18    2024  Marcus Freeman    Riley Leonard  269  403  66.7  2861  21    8   
    23    2025  Marcus Freeman          CJ Carr  195  293  66.6  2741  24    6   
    27    2026  Marcus Freeman          CJ Carr  216  319  67.7  2697  24    3   

        SACK    RTG  
    0     18  154.0  
    1      6  113.3  
    3     14  149.1  
    6     25  144.3  
    9     32  152.2  
    12    15  155.3  
    15    14  159.5  
    18    20  139.6  
    23    12  168.1  
    27     4  162.1  

3. Who had the more efficient players when it came to catching the ball? 

First thing that I want to do is import the data on who had the better catchers per position for each era of coaching. I will be looking at WRs, TEs, and RBs for this potion of the project.

``` python
receiving_kelly = pd.read_csv("nd_receiving_kelly_2018_2021.csv")
receiving_freeman = pd.read_csv("nd_receiving_freeman_2022_2026.csv")

receiving_all = pd.concat([receiving_kelly, receiving_freeman], ignore_index=True)

pos_era = receiving_all[receiving_all["Position"].isin(["WR", "TE", "RB"])].groupby(["Era", "Position"])[["REC", "YDS", "TD"]].sum().reset_index()
era_totals = receiving_all.groupby("Era")["YDS"].sum().reset_index().rename(columns={"YDS": "Total_Era_YDS"})

pos_era = pd.merge(pos_era, era_totals, on="Era")
pos_era["Yard_Share_Pct"] = (pos_era["YDS"] / pos_era["Total_Era_YDS"] * 100).round(1)

print(pos_era)
```

                  Era Position  REC   YDS  TD  Total_Era_YDS  Yard_Share_Pct
    0     Brian Kelly       RB  127  1200   8          13146             9.1
    1     Brian Kelly       TE  264  2930  27          13146            22.3
    2     Brian Kelly       WR  626  8672  69          13146            66.0
    3  Marcus Freeman       RB  193  2000  19          15037            13.3
    4  Marcus Freeman       TE  262  3002  30          15037            20.0
    5  Marcus Freeman       WR  696  9617  79          15037            64.0

After looking at this portion of the data, the stats are INSANE. I first looked at Brian Kelly's stats and was like wow 1,200 receieving yards for an RB is not bad. Then I looked at how Freeman's RBs catch the ball, and they have recorded a total of 2,000 yards. Then I loooked at TEs. Freemans TEs recorded 3,002 yards. Meanwhile Kelly's recorded 2,930 yards. Close in numbers, but Freeman wins this matchup as well. Finall, I checks out the WR statics. Clearly Freeman knows how to move the ball through the air because his WR core recorded a combined 9,617 receiving yards. Meanwhile Kelly had 8,672, which is rather mediocre in comparison to Marcus Freeman. 


``` python
plt.figure(figsize=(8, 4))
sns.barplot(data=pos_era, x="Position", y="Yard_Share_Pct", hue="Era")
plt.title("Notre Dame Receiving Yard Share by Position (2018-2026)")
plt.ylabel("Share of Total Receiving Yards (%)")
plt.ylim(0, 85)
plt.show()
```

![](readme_files/figure-commonmark/cell-14-output-1.png)

And finally, I want to get the names of the players who contributed to the stats above. 


``` python
kelly_top_rec = receiving_kelly.groupby("Player")[["REC", "YDS", "TD"]].sum().sort_values("YDS", ascending=False).head(5)
freeman_top_rec = receiving_freeman.groupby("Player")[["REC", "YDS", "TD"]].sum().sort_values("YDS", ascending=False).head(5)

print("Brian Kelly Era Top 5 Receivers:")
print(kelly_top_rec)

print("\nMarcus Freeman Era Top 5 Receivers:")
print(freeman_top_rec)
```

    Brian Kelly Era Top 5 Receivers:
                      REC   YDS  TD
    Player                         
    Chase Claypool    116  1676  17
    Michael Mayer     113  1290   9
    Chris Finke        90  1027   6
    Kevin Austin Jr.   54   996   7
    Javon McKinley     53   985   7

    Marcus Freeman Era Top 5 Receivers:
                      REC   YDS  TD
    Player                         
    Jordan Faison     154  2042  16
    Jaden Greathouse   90  1346  11
    Mitchell Evans     75   882   5
    Jayden Thomas      64   838   7
    Michael Mayer      67   809   9



Brian Kelly's best receiver was Chase Claypool. Claypool had 116 receptions for 1,676 yards and 17 touchdowns. When thinking about YPC, Javon McKinley, had the most yards per catch in the Kelly era, with about 18.58 yards per reception. 

In the Marcus Freeman era, Jordan Faison and Jaden Greathouse have been a dominant duo. Faison has a total of 154 receptions, 2,042 yards, and 16 total touchdowns. Greathouse has 90 receptions fo 1,346 yards and 11 touchdowns. These two have been an elite duo for Freeman and the Irish. 


In conclusion, Marcus Freeman has obviously been the better coach for the Fighting Irish. Not only does he embody everything Notre Dame is during his everyday life, but also as a coach. Marcus Freeman remains supreme! 
