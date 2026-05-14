# Summary of ratio change method

The ratio change method is a simple method to update census population estimates for Enumeration Areas (EA) in Malawi (persons, households, etc) by using the ratio change of a separate data source as a proxy for change in the population

For our initial implementation of the ratio change method, we take the ratio of buildings estimated in each Malawi EA from Google footprint data from 2018 and 2023. We then apply this ratio to the 2018 Census estimate of households for each EA, to give an updated estimated number of households for 2023. 

For example, a Malawi EA may have:
* Google footprint data - count of buildings in 2018 = 100, count of buildings in 2023 = 150
* Ratio of Google footprint data from 2023-2018 = 1.5
* The estimate number of households from the 2018 Census = 300
* Ratio change of Census households = 300 * 1.5 = 450

Quality of estimates is measured by comparing the updated household estimate to the number of households estimated from the most recent survey data, the absolute error is simply:
* number of households from the survey - number of households estimated from ratio change
* Three surveys are available to us with household estimates for EAs; the ICT (2023), the IHS (December 2024) and the NACA (August 2024). Most EAs only have an estimate from one source
, however where there are estimates from multiple surveys, the most recent one is taken.
* Are we certain on the quality of the survey estimates? Is one survey better than another?

We can also get the absolute error of the WorldPop modelled estimate number of households. This means we can compare the WorldPop model to the ratio change method by summarising the absolute error between the two methods. We calculate:
* Mean Absolute Error (MAE) - average of absolute error values across all Malawi EAs
* Variance of Absolute Error - standard deviation of absolute error values across all Malawi EAs
* Max Absolute Error - maximum absolute error value from all Malawi EAs

We can also summarise performance from the ratio change vs WorldPop method by summarising the estimated number of households for each Malawi EA. For example:
* Maximum EA household estimate
* Minimum EA household estimate
* Total number of EAs over a given threshold (300 households for Urban EAs, 200 households for Rural EAs), which we also express as a percentage
* Total number of EAs under a given threshold (100 households for both Urban and Rural EAs)


# Performance of Ratio Change method vs initial WorldPop method

## Summary of absolute error - urban
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;}
.xl64
	{font-weight:700;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Method | max_abs_error | sd_abs_error | mean_abs_error
-- | -- | -- | --
model_abs_error | 1705 | 102.6641497 | 77.43739635
ratio_abs_error | 776.6196441 | 64.94645663 | 65.45033271



</body>

</html>





## Summary of absolute error - rural
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;}
.xl64
	{font-weight:700;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Method | max_abs_error | sd_abs_error | mean_abs_error
-- | -- | -- | --
model_abs_error | 4151 | 265.7733351 | 215.039267
ratio_abs_error | 540.7403809 | 65.69975957 | 66.62777277



</body>

</html>






## Summary of estimated households - urban
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;}
.xl64
	{text-align:center;
	vertical-align:middle;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Metric | Max | Min | Sum_over_threshold | Sum_less_100hh | Total | Too_big_perc | Not_too_big_count
-- | -- | -- | -- | -- | -- | -- | --
HH_Model | 4763 | 34 | 2187 | 7 | 2770 | 78.95306859 | 583
census_ratio | 1592.963902 | 0.987518261 | 684 | 74 | 2767 | 24.71991326 | 2083
bldgs_ratio | 5.921798891 | 0.69324077 | 0 | 2770 | 2770 | 0 | 2770



</body>

</html>



## Summary of estimated households - rural

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/plummm/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;}
.xl64
	{font-weight:700;
	text-align:center;
	vertical-align:middle;}
.xl65
	{text-align:center;
	vertical-align:middle;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Metric | Max | Min | Sum_over_threshold | Sum_less_100hh | Total | Too_big_perc | Not_too_big_count
-- | -- | -- | -- | -- | -- | -- | --
HH_Model | 4114 | 0 | 8369 | 1749 | 15961 | 52.43405802 | 7592
census_ratio | 1552.81559 | 0 | 7792 | 1694 | 15944 | 48.87104867 | 8152
bldgs_ratio | 31.34113597 | 0 | 0 | 15979 | 15964 | 0 | 15964



</body>

</html>


# Location of code and data

### Code
* malawi_ratio_change.R on ons-compatibility-ratiochange branch

### Data
* https://officenationalstatistics.sharepoint.com/sites/dscdsc/Pro/Forms/AllItems.aspx?id=%2Fsites%2Fdscdsc%2FPro%2F2%2E%20Squads%2FSIADS%2FInternational%20Projects%2FWorldPop%20Malawi%202025%2D26%2FData%20Limited%20Access%2Fdata%2Fratio%5Fchange%5Fdata&viewid=0d0e2855%2Dec81%2D4dab%2D8eb3%2D8a0d07ae59fe
