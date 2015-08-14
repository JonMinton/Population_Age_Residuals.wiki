# 1. Background and introduction

The research describes in this paper began with an enthusiasm at recent evidence that life expectancies throughout Europe have increased and age specific mortality rates at almost all ages have reduced, but also concern that some of the reported reduction in age specific death rates could be more apparent than real. 

## 1.1 Initial motivating concern
This is because, we reasoned, an age specific death rate needs both accurate counts of deaths and of population sizes, and as Europe has become more politically and economically integrated, and economic migration between European nations, at least within the EU, has become easier, so the 'flow' and 'velocity' of population flows between EU nations will have increased. This increase in intra-European population flow rates could then lead to population counts within any particular European country becoming out of date faster and more unreliable. In particular, we were concerned about the possibility of double counting of European citizens becoming a substantial mechanism for the downwards biasing of age-year specific death rates, and by extension life expectancy trends. A motivating example for us was to imagine a young, unemployed adult in country A, dependent on his or her parents rather than on any particular social insurance benefit, moving to country B and finding employment. As a worker in in country be, presumably in the formal rather than informal economy, this individual would then enter the population records for country B as a result of paying tax on income. But if this individual were not drawing any benefits in country A, no similar event may have led to them becoming 'de-registered' in that country. Thus the individual appears 'on the books' of both countries' population counts. Crude death rates for people of his or her age will then be biased downward as the population count estimates are inflated upwards. 

## 1.2 Operationalisation 

In the absence of highly detailed and consistent population records between all European countries and beyond, we instead used an indirect approach, using data from the Human Mortality Database (HMD) to produce age and year specific crude mortality rates for males and females, and for different groupings of European countries, as well as for Europe overall.

Using the same population and death count data, we also estimated, for each sex, age and year, the population counts that would be expected from the previous year's recorded death and population counts, and used discrepancies between the actual and the expected counts to produce a measure we call proportionate population residual (PPR). 

Our initial interest was in exploring whether CMRs and PPRs are negatively correlated, as this finding would support our hypothesis that CMRs have been biased downwards through denominator inflation. However, we also recognized that such a finding may be localized to particular regions within Europe, to particular periods of time, and to particular age groups. In order to explore and understand thse broader issues better, we calculated CMRs and PPRs separately for different regions within Europe: Northern Europe, Western Europe, Southern Europe, and Eastern Europe. PPRs within smaller number of countries are in general more an indication of the genuine migration flows from inside and outside the region, and less of miscounting in individual countries within that region, and so differences in PPRs,s at different scales of country aggregation can help indicate how much the PPR signals miscounting due to intra-regional migration rather than migration between regions. 
The main contribution we make in this paper is likely to be methodological rather than substantive, however, as in the process of exploring our initial suspicions about over-counting in Europe, we made an number of important refinements to the methods of visualizing demographic data presented as Lexis surfaces, exploring differences and relationships between population grounds and regions, and in exploring complex patterns of association and correlation between two demographic variables. Although we found some evidence in support of our motivating hypothesis, we also found strong evidence of a number of broader trends and patterns in the data, highlighting both patterns of migration and mortality trends in different parts of Europe, different degrees of exposure to external migration, different trends of in-migration and out-migration between these European sub-regions, and artefacts of the data collection and record keeping and imputing processes used by the HMD researchers and individual statistical agencies that supply data to the HMD. The code used to produce the analyses, and produce the results presented here, are freely and publicly available on GitHub, and so are fully replicable and extendable to other analyses possible using the HMD data. 

The rest of this paper is structured as follows. In section two we provide slightly more background to the EU and Europe, including differences between European regions in terms of trends in population migration and mortality. We also discuss the eastwards expansion of the EU, and the implications of this for migration flow patterns within the EU and affiliated countries. In section three we discuss the Human Mortality Database (HMD), its history and origins, geographic and temporal scope, and the variables from this dataset used in the analysis. In section four we describe two measures we derived from the HMD data. 
In section five we introduce and discuss the concept of the Lexis surface, and how visual presentation of data as Lexis surfaces can help us identify complex trends within by exploring large amounts of data at once . Within section five we describe the four types of Lexis surface visualization used in our analysis: level plots, shaded contour plots (SCPs), composite shaded contour plots (CSCPs), and windowed correlation plots. The last two of these methods are new, to the best of our knowledge, and allow for associations between two variables over the same range of year and age to be explored. 
In section six we present the results for the European region as a whole, and in section seven we present the results for each of the four regions (Northern, Western, Easter, and Southern) within Europe. 
Finally, we conclude the paper in section eight, which summarizes the main findings, discusses limitations with the data and analyses presented, and proposes further research using some of the methods presented here. 


# 2. Europe and the EU

[write stuff here]

# 3. Data: The Human Mortality Database

[write stuff here]

# 4. Variables: CMR and PPR 

[write stuff here]

# 5. Lexis surface Visualisations

[write stuff here]

# 6. Results

## 6.1 Europe Overall

### 6.1.1. CMR - longer term

![CMR - longer term](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_cmr.png)

Figure X shows the SCP for Europe as a whole. produced by aggregating together sex,year and age specific population counts and death counts from each of the countries. The mortality rates are presented on the llog scale with base 10, so each labelled contour indicates the exponent alpha in 10^alpha which produces an the CMR on the identity scale. For example, -1 indicates a CMR of 10^-1 or 1-in-10, risk of dying i nthe next year, -2 indicates a 1-in-100 risk of dying in the next year, and so on.

The features and properties of the SCPs have been discussed extensively elsewhere, and a familiarity with and understanding of how to interpret SCPS is required in order for the reader to gain from the analysis of the figures that follows. Readers not familiar with this approach are encourage to refer to Appendix X for a brief overview of SCPs before proceeding, and are referred to the additional literature described in the appendix for further information and examples.

The SCP in figure X comprises thousands of data points, and contains a number of important patterns. A number of features of the SCP include:

1) A diagonal 'scar' in the pattern of running from the bottom left third to the top right of both male and female subfigures. This is a cohort effect associated with being born in the wake of World War 1, and has been discussed at some length elsewhere.

2. A series of chevron patterns in the contours running horizontally in the bottom fifth of both genders' SCPs. These are 'protective childhood effects': indicating rapid declines in mortality risks associated with childhood years. The concentration of the contour lines which form the upper halves of these chevrons around the age of 18 years indicates that much of this rapid reduction in mortality risk is lost upon adulthood, the ages of transition from childhood to adulthood being largely consistent over the six decade time frame presented. Comparisons of the ratios of male to female age-year specific mortality risks indicate shows that the first few years of childhood are more hazardous in most populations within the HMD for males than females, with the relationship between mortality risk and age over the ages from around 18 to 30 years tending to peak within the first three years of adulthood for males, before falling back to a plateau until the around the age of thirty five years. By contrast the mortality risk profiles for females tends not to 'overshoot' for the first few years of adulthood, but instead to rapidly reach and then remain at a relatively constant level until around the mid thirties. 

3. From around the mid thirties onwards and throughout almost the entire period: the slight upwards slopes of a large number of contour lines. These show long term trends towards reduced age-specific mortality risk at almost all ages in later adulthood. Again, these patterns have been discussed elsewhere, are present for almost all developed world nations (except Russia) and for many countries have been continuing since before 1900. It can be useful to think of each shade or contour line as a hurdle whose height corresponds to its value. A cohort of individuals must cross a different hurdle each year in order to continue to the next year of age in the next year. What the long term trends indicate is that many of the particular hurdles of particular heights have moved back to over later ages. ( or stages in the 'life course'). Period based life expectancy estimates are equivalent to assuming that, after a particular year, none of these contour lines move up or down over the Lexis surface, and instead become horizontal. Trends over many decades indicate that this is an implausible projection over the longer term.

A slightly more subtle feature in the SCPs are the sharply rising contours, labelled -3.0 and -3.2 for males and -3.6 for females, which cross vertically up the Lexis surface and over the region 18 <a < 35 and 2000 < t < 2010. These suggest that over the period, and possibly during the early 1990s for females as well, the age-specific mortality rates reduced in Europe at an unprecedented rate. Unlike the gently risking contour lines associated with older ages, which had been continuing to move upwards for decades, the gradient of these contour lines is so steep as to be almost vertical, a level of abruptness which may be suggestive of the kind of statistical artefact that initially concerned us. 

### 6.1.2. CMR - age/year localised 

![short cmr ](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_short_overall_cmr.png)

To explore these sections of the Lexis surface more carefully we draw a new map, narrowed down on 1970 <t < 2010 and 20 < a < 50, and rescaling the contours presented and level shading to the smaller range of age-specific mortality rates within this region. Figure XXX presents this. The contracts between the long-term trends in the age-specific mortality rates at 35 < a < 50, and the abrupt decreases in age-specific mortality at 20 < a < 35 is clear. For example, compare the contour line labelled -3.0 with -3.5 and -3.6 for males, and the contour line labelled -2.7 with -3.0 for males. In both cases, though especially for females, the contour line that crosses the older age region has been continuing upwards to higher ages almost linearly, whereas the younger age contours appear much more abrupt and non-linear, risking vertically, before running parallel with higher adjacent contours.

Another important pattern this 'zoomed in' SCP shows is in the differences between males and females in the early 1990s - for example, look at the contour line labelled -2.8 for males and contract it with the contour labelled -3.2 for females. The male contour line drops abruptly over the years 1987 to 1991, before plateauing for four years, then rising again. The equivalent female contour line perhaps no longer rises at the same rate over this period, but the dip - a moving forward of mortality risks to older ages - is not apparent. The extent to which this overall dip is due to trends in Eastern Europe will be explored later. 

### 6.1.3. PPR long term

![long ppr](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_ppr.png)

Figure xxx shows PPR, presented as value per 1000, for the whole of Europe for 1 <= a <= 90, and 1951 <= t<= 2001. The values over this Lexis surface are more discontinuous than for mortality rates and so a level plot rather than an SCP is used. The magnitude of the maximum value presented is 20, with magnitudes above this level truncated to these limits, so some of the values represented with the darkest shades of red or blue have magnitudes in excess of thse values.

Some immediately identifiable patterns in the data include:

1) period effects in years 1959 and 1956. These indicate strong discontinuities in the data from the preceding years, either due to the introduction of new countries to the data being aggregated, or to changes in the recorde keeping processes within one or more countries in these years. They could also indicate changes in how population and death counts are estimated and enumerated by the HMD. 

**ACTION: Review methods guide and first year of countries in the dataset**


2) An age effect discontinuity at age 80 years, which has become fainter over time. This is an artefact of a different method being used to estimate death counts and population counts from the ages of 80 years and above within the HMD, as historically many countries did not include sufficiently age disaggregated counts above this age. **details of HMD methods here** The reducing intensity of the shades at this age in recent years seems to suggest reduced model dependency for the more recent data, which ould be consistent with improved data quality for older persons over time. 

3) Two apparent cohort effects, appearing as two alternatively colour diagonal streaks running through the top right quarters of the figures. The origin of the first of these cohorts seems to be the year 1981, and the second 1922 **confirm...**) The first indicates that at older ages population counts were consistently less numerous than expected; the second a consistent 'over-count'. **offer possible explanations**

4) A generally 'streaky', vertical appearance to both maps, with vertical bands of reds and blues appearing every few years. These seem to reflect the use of censuses from individual countries to correct population counts. Two prominent streaks are 1963, which is redder than the previous years, and 1971, which is bluer. This suggests that in the first case population counts were adjusted upwards, and in the second case were adjusted downwards, as a result of census data. Another clue of the effect of census corrections is in the localized appearance of some diagonal bands between nearby periods marked by the vertical streaks. For example, between 1975 and 1980 diagonal lines are apparent in middle age. Similar bust stronger diagonal streaks are also apparent during the 1950s. Such diagonal inter period streaks appear to have become less common over time, reflecting both longer numbers of countries being aggregated meaning that the values from a single country are 'washed out' to an extent), and improved quality of record keeping. Within the regional version of the is lattice plot the importance of census corrections can be explored further by comparing the subplots for Northern Europe, which has very good record keeping processes, with Eastern Europe, whose estimates are likely to be more census dependent.


The regions of the surface which are of most interest to us are 1987 <= t <= 2010, and approximately 1 <= a <= 40. The first pattern to notice here is a vertical streak in the year 1988, which for males is blue over 20 <= a <= 40, and red at older ages. After this year a number of other vertical streaks are apparent age years 1990, 1993, and then again in 2004. Unlike earlier vertical streaks which appear linked to population count corrections, these are more localised to particular age ranges, and less clearly localised to single years. The first of these two disruptions, of course, appears near the end and following the collapse of the USSR; and the second wave of disruption follows the eastwards expansion of the EU, granting freedom of labour mobility to an estimate XXX of people in Eastern Europe. For both males and females a horizontal streak is also apparent at age 20. These features make the pattern distinct from those described earlier, and so less likely to be artefacts of individual countries population count corrections. 
We suggest instead they reflect genuinely greater mobility flow velocities within European countries within these years, and in particular among young adults. 


### 6.1.4. PPR age-year localised


![short ppr](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_short_overall_ppr.png)


Figure XXX 'zooms in' on the regions of the Lexis surface where these last few patterns are most apparent, 1970 <= t<= 2011, and 20 <= a <= 50. An SCP is used because overall the surface is less discontinuous than in fig XXX, meaning that the contours can be added and labelled without significantly obscuring the levels themselves. To avoid drawing too much attention to the concourses they have been drawn in with a light gray rather than stronger colour.


The 'zoomed in' PPR figure shows the magnitude of the positive PPR in the 2000s to have been greater than in the 1990s, the 1980s, and most of the 1970s, and to be concentrated amongst young adults. The contour lines are drawn at PPR values two units apart within the range -20 to +20 (i.e. -20, -18, -16, and so on) and so the corresponding PPR values of particular cells can be identified fairly precisely. From the contours we know that the PPR values peaked at a range between +16 and +18 per 1000 for females, aged 22 years, and in 2006; and for males peaked at a value of around 14, in 24-26 year olds, and in 2003. High PPR values are present from around 2004 onwards, mainly until 2008. We can see that after 2008 values still remain at high levels. For example, for females within the age range 2- to 25 years PPR tended to be in the 10-12 range; and for males of the same age range PPR values have been around 2--25. For both sexes, PPR values decrease with age after the peak PPR ages described before. For example, for females in 2006 the rates are highest at slightly above 16 at age 23, then drop to 14 by age 24, to 12 by age 26, to 10 by age 29, 8 by age 32, and to 4 by age 37. For males in the same year PPR was 12 at age 26, 10 at age 30, 8 at age 31, and 4 at age 38. By around the age of 50 years PPR values have reduced close to zero for both sexes. 

A foreshadowing of the large PPR values which occurred from 2004 is seen to have occurred, for both sexes, after the year 1987. PPR values at age 25, for example, are shown to increase to 6 in 1990, then to 8 in 1992, before settling back close to zero from around 1994 onwards. For females the equivalent increases at age 25 years were to 4 in 1990, with again an decrease from the mid 1990s onwards.

Before 1988, PPR values had tended to be around zero, except for the years 1972-4, when they were elevated, peaking above 10 for 23 year old males. **See if another EU expansion **

In the next section we look to see if the two variables we have mapped so far, PPR and log 10 CMR, could be associated, and in particular if there is evidence that high PPR values are linked with reduced CMR values. 


## 6.2. Associations explored using Composite Shaded Contour Plots


As mentioned in section XXX, SCPs involve visual redundancy in the information they present, with the same variable represented both using coloured cells (level plots) and labelled contour lines (contour plots). As the amount of data being conveyed visually is large this visual redundancy is generally useful, as it provides two complementary clues as to true values and patterns to the viewer. However it also means we can represent exactly twice as many points of data within the same image, by having one variable, in our case PPR, represented by colour/shade, and the other variable, in our case log CMR, represented by the contour lines. In this example PPR is better represented by the levelplots because both colour and shade represent something different, the shade indicating a magnitude of difference from zero, and the colour the direction of the difference from zero. However in many other examples the choice about which of two variables to represent using shade/colour, and which to represent using contour lines, may be arbitrary. 

Of particular interest in the CSCPs presented below are general or localised examples of the contour lines appearing to be 'drawn towards' or 'repelled away' from high PPR values. In particular, our motivating concern, that reductions in age-specific mortality could in part be an aftefact of over-counting, which would lead to high positive PPR values, would therefore be signalled by contour lines which appear to be 'repelled by,, i.e. to bend sharply away from, red cells, with the degree of apparent 'repulsion' of the contour lines appearing to be positively related to the darkness of these cells. Conversely, this hypothesis would suggest that the contour lines would appear to be 'attracted to' blue cells. 

### 6.2.1. Long-term CSCP

![long term composite](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_composite.png)

Figure XXX shows the CSCP for all ages up to 90 years and for the years from 1950 to 2011. The contour lines, representing log mortality rates using a base 10 scale, have been placed quite sparsely apart, at intervals of 0.5, because the image is already quite complex, and the total range of age-specific log mortality rates is large given the wide range of ages. However, this resolution of contour lines is still enough to identify some important potential associations between the PPRs and CMRs. Two such associations, in particular, are very clear from this image, and present for both sexes. 

The first of these two patterns is the apparent association between the two nearby PPR 'ridges', which appear as diagonal streaks running diagonally, up and right along the Lexis surface, and reaching, age age 90 years, the year 2006 for the negative PPR streak, and 2010 for the positive PPR streak. As mentioned previously, the blue streak indicates suggests a cohort effect with its origin in 1914, and the red streak a cohort effect with its origin in 1920. **Need to discuss this from a historical/methodological viewpoint** 

Importantly from our perspective, the CMR contour lines appear to be 'disrupted' by the PPR ridges for both sexes, with the red PPR ridges being associated with the contour lines moving downwards, indicating slightly elevated CMRs than would otherwise be expected given broader trends in age-specific mortality; and more speculatively the blue ridge being associated with an opposite effect, a nudging upwards of the contour lines indicating a very slight possible 'positive cohort effect'. The negative cohort effect associated with being born in the wake of the first world war has been discussed at length elsewhere, but the association shown here with ridges in PPR values suggests that the some of this additional apparent excess mortality could be artefactual. 

The second pattern we can clearly see in this image, which seems strong indication that our initial hypothesis was correct, is shown by the routes taken by the -3.5 contour line for females, and the -3.0 contour line (a 1/1000 risk of death in the next year) for males. We can see clearly that for both sexes these contour lines, after moving gradually up to older ages since the 1970s, then move up very abruptly upwards in the early 2000s. Importantly, for both sexes the contour lines appear as if they are 'repelled by' the prominent cluster of red PPR values, associated with younger adults from around 2004 onwards, for both sexes. The abruptness of the rise of this contour, if taken at face value, suggests an unprecedented decrease in the age-specific mortality risk of death for Europeans in the early to mid 2000s, unlike anything observed in at least fifty years previously. The co-occurrence of this apparent rapid drop in age-specific mortality with an unprecedentedly high cluster of PPR values instead provides a strong hint that an artefactual explanation is more plausible. 

### 6.2.2. Localised CSCP

![short term composite](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_short_overall_composite.png)

Figure XXX shows a 'localised' CSCP, focusing on the age region 20 to 50, and the years from 1970 to 2011. As with figure XX, the shading and colour indicates PPR, and the contour lines indicate specific log mortality rates. 

Looking at this figure, we can see again that the PPR peaks in the 2000s appear to be associated with reductions in age specific mortality rates for younger adults. In particular, if we look at the contour in the bottom right quadrant of the male subplot labelled -3.0 , and the contour line labelled -3.5 in the bottom right quadrant of the female subplot, we see that in both subplots these particular contours rise sharply, almost vertically, in the early 2000s, indicating rapid reductions in ASMRs for young adults after this period. Visually, this gives the appearance of the contour lines 'avoiding' the positive PPR peaks.

We can also see evidence that the positive PPR peak for young adults in the 2000s was not the first, and that something similar may have occurred in the years following 1989. In these years there are also vertical bands of positive PPR, though these are smaller in magnitude and less localised than the PPR change which occurred in the 2000s. For males, especially, there is also an indication that these were associated with reductions in ASMRs at younger ages. In particular, we see the contour line labelled -2.9 moving up almost vertically in the male sub-plot. The contour in the equivalent region within the Lexis surface for females, -3.4, shows a similar pattern but the effect is not as strong.

There is also an indication that the positive association is not consistent over time and age. In particular, the positive PPRs for males aged between 30 and 40 was associated with a dip in ASMRs in the early 1990s. The reasons for this will become more apparent when we look at PPRs and ASMRs by regions within Europe. This suggests that if there is an inverse association between PPR and ASMR then it is likely to be a relatively recent phenomena. 

### 6.3.1. Windowed correlation plot

![Overall Corrs](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_corrs.png)


Figure XXX quantifies some of the associations identified in the previous few figures. What is shows is a series of 'windowed correlations', for each 'cell', the Spearman correlation between log ASMRs and PPRs for that cell, and all 'cells' up to six years before and after that cell, and all ages between six years younger and older. In total this means that each cell represents the correlations between 169 pairs of values. This window size of six cells was chosen in order to provide a reasonable compromise between the cell sample size, i.e. the total number of observations used to produce the correlations, and producing correlations that are focused enough to be able to pick up fairly localised effects. The code use to produce these analyses are available with this manuscript, and the effect of different window sizes on the results can be explored.

Figure XXX confirms, but also quantifies, the main apparent association that the previous figures suggested: that a strong negative correlation has existed between PPRs and ASMRs for young adults since the early 2000s. We see this most clearly with the very dark blue patches of cells associated with females in their mid twenties after 2000, and males slightly older. In both cases, these patches peak at above -0.8. We also see that fairly strong negative correlations are also apparent for adults at almost all ages over twenty, after 2000, suggesting that the risk of denominator inflation biasing ASMRs may be a problem at older ages as well. 

We also see some some other important patterns in the data. For example, positive rather than negative associations between PPR and ASMR for female children in the mid 1990s and early 1980s, and age effects, associated with the early to mid twenties, which have been present from before the 1960s, but which are negative for females and positive for males. We point out these patterns not in order to suggest explanations for them, but simply to note that they may warrant further explanation. The figures presented in the next section of this manuscript, presented for each of the regions within Europe, can offer clues about the most likely causes of these and other patterns. 


## 6.4. Discussion of aggregated results

...

# 7. Results within regions

## 7.1 Introduction

In this section we disaggregate the results presented above further, subdividing Europe into four regions - Southern Europe, Northern Europe, Western Europe, and Eastern Europe. Different processes and trends have occurred in each of these regions, and the disaggregation makes it easier to see these differences. Whereas PPRs within Europe as a whole, comprising many countries with migration flows between countries, are indicative of miscounting due to the velocity of migration flows and less than full integration of record keeping systems, PPRs within smaller regions comprising a number of countries, or for a single country or regions within that country, are more likely to be the result of inwards and outwards patterns of migration. By looking at how patterns of positive PPR within one European region coincide with negative PPR within another European region, we can therefore get a clearer sense of the direction and extent of migration flows between these regions, even in the absence of the migration records themselves. 

Lattice plots of CMRs can also tell us about differences in health trajectories between European regions.


## 7.2 SCP lattice, overall

![CMR Lattice ](# 1. Background and introduction

The research describes in this paper began with an enthusiasm at recent evidence that life expectancies throughout Europe have increased and age specific mortality rates at almost all ages have reduced, but also concern that some of the reported reduction in age specific death rates could be more apparent than real. 

## 1.1 Initial motivating concern
This is because, we reasoned, an age specific death rate needs both accurate counts of deaths and of population sizes, and as Europe has become more politically and economically integrated, and economic migration between European nations, at least within the EU, has become easier, so the 'flow' and 'velocity' of population flows between EU nations will have increased. This increase in intra-European population flow rates could then lead to population counts within any particular European country becoming out of date faster and more unreliable. In particular, we were concerned about the possibility of double counting of European citizens becoming a substantial mechanism for the downwards biasing of age-year specific death rates, and by extension life expectancy trends. A motivating example for us was to imagine a young, unemployed adult in country A, dependent on his or her parents rather than on any particular social insurance benefit, moving to country B and finding employment. As a worker in in country be, presumably in the formal rather than informal economy, this individual would then enter the population records for country B as a result of paying tax on income. But if this individual were not drawing any benefits in country A, no similar event may have led to them becoming 'de-registered' in that country. Thus the individual appears 'on the books' of both countries' population counts. Crude death rates for people of his or her age will then be biased downward as the population count estimates are inflated upwards. 

## 1.2 Operationalisation 

In the absence of highly detailed and consistent population records between all European countries and beyond, we instead used an indirect approach, using data from the Human Mortality Database (HMD) to produce age and year specific crude mortality rates for males and females, and for different groupings of European countries, as well as for Europe overall.

Using the same population and death count data, we also estimated, for each sex, age and year, the population counts that would be expected from the previous year's recorded death and population counts, and used discrepancies between the actual and the expected counts to produce a measure we call proportionate population residual (PPR). 

Our initial interest was in exploring whether CMRs and PPRs are negatively correlated, as this finding would support our hypothesis that CMRs have been biased downwards through denominator inflation. However, we also recognized that such a finding may be localized to particular regions within Europe, to particular periods of time, and to particular age groups. In order to explore and understand thse broader issues better, we calculated CMRs and PPRs separately for different regions within Europe: Northern Europe, Western Europe, Southern Europe, and Eastern Europe. PPRs within smaller number of countries are in general more an indication of the genuine migration flows from inside and outside the region, and less of miscounting in individual countries within that region, and so differences in PPRs,s at different scales of country aggregation can help indicate how much the PPR signals miscounting due to intra-regional migration rather than migration between regions. 
The main contribution we make in this paper is likely to be methodological rather than substantive, however, as in the process of exploring our initial suspicions about over-counting in Europe, we made an number of important refinements to the methods of visualizing demographic data presented as Lexis surfaces, exploring differences and relationships between population grounds and regions, and in exploring complex patterns of association and correlation between two demographic variables. Although we found some evidence in support of our motivating hypothesis, we also found strong evidence of a number of broader trends and patterns in the data, highlighting both patterns of migration and mortality trends in different parts of Europe, different degrees of exposure to external migration, different trends of in-migration and out-migration between these European sub-regions, and artefacts of the data collection and record keeping and imputing processes used by the HMD researchers and individual statistical agencies that supply data to the HMD. The code used to produce the analyses, and produce the results presented here, are freely and publicly available on GitHub, and so are fully replicable and extendable to other analyses possible using the HMD data. 

The rest of this paper is structured as follows. In section two we provide slightly more background to the EU and Europe, including differences between European regions in terms of trends in population migration and mortality. We also discuss the eastwards expansion of the EU, and the implications of this for migration flow patterns within the EU and affiliated countries. In section three we discuss the Human Mortality Database (HMD), its history and origins, geographic and temporal scope, and the variables from this dataset used in the analysis. In section four we describe two measures we derived from the HMD data. 
In section five we introduce and discuss the concept of the Lexis surface, and how visual presentation of data as Lexis surfaces can help us identify complex trends within by exploring large amounts of data at once . Within section five we describe the four types of Lexis surface visualization used in our analysis: level plots, shaded contour plots (SCPs), composite shaded contour plots (CSCPs), and windowed correlation plots. The last two of these methods are new, to the best of our knowledge, and allow for associations between two variables over the same range of year and age to be explored. 
In section six we present the results for the European region as a whole, and in section seven we present the results for each of the four regions (Northern, Western, Easter, and Southern) within Europe. 
Finally, we conclude the paper in section eight, which summarizes the main findings, discusses limitations with the data and analyses presented, and proposes further research using some of the methods presented here. 


# 2. Europe and the EU

[write stuff here]

# 3. Data: The Human Mortality Database

[write stuff here]

# 4. Variables: CMR and PPR 

[write stuff here]

# 5. Lexis surface Visualisations

[write stuff here]

# 6. Results

## 6.1 Europe Overall

### 6.1.1. CMR - longer term

![CMR - longer term](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_cmr.png)

Figure X shows the SCP for Europe as a whole. produced by aggregating together sex,year and age specific population counts and death counts from each of the countries. The mortality rates are presented on the llog scale with base 10, so each labelled contour indicates the exponent alpha in 10^alpha which produces an the CMR on the identity scale. For example, -1 indicates a CMR of 10^-1 or 1-in-10, risk of dying i nthe next year, -2 indicates a 1-in-100 risk of dying in the next year, and so on.

The features and properties of the SCPs have been discussed extensively elsewhere, and a familiarity with and understanding of how to interpret SCPS is required in order for the reader to gain from the analysis of the figures that follows. Readers not familiar with this approach are encourage to refer to Appendix X for a brief overview of SCPs before proceeding, and are referred to the additional literature described in the appendix for further information and examples.

The SCP in figure X comprises thousands of data points, and contains a number of important patterns. A number of features of the SCP include:

1) A diagonal 'scar' in the pattern of running from the bottom left third to the top right of both male and female subfigures. This is a cohort effect associated with being born in the wake of World War 1, and has been discussed at some length elsewhere.

2. A series of chevron patterns in the contours running horizontally in the bottom fifth of both genders' SCPs. These are 'protective childhood effects': indicating rapid declines in mortality risks associated with childhood years. The concentration of the contour lines which form the upper halves of these chevrons around the age of 18 years indicates that much of this rapid reduction in mortality risk is lost upon adulthood, the ages of transition from childhood to adulthood being largely consistent over the six decade time frame presented. Comparisons of the ratios of male to female age-year specific mortality risks indicate shows that the first few years of childhood are more hazardous in most populations within the HMD for males than females, with the relationship between mortality risk and age over the ages from around 18 to 30 years tending to peak within the first three years of adulthood for males, before falling back to a plateau until the around the age of thirty five years. By contrast the mortality risk profiles for females tends not to 'overshoot' for the first few years of adulthood, but instead to rapidly reach and then remain at a relatively constant level until around the mid thirties. 

3. From around the mid thirties onwards and throughout almost the entire period: the slight upwards slopes of a large number of contour lines. These show long term trends towards reduced age-specific mortality risk at almost all ages in later adulthood. Again, these patterns have been discussed elsewhere, are present for almost all developed world nations (except Russia) and for many countries have been continuing since before 1900. It can be useful to think of each shade or contour line as a hurdle whose height corresponds to its value. A cohort of individuals must cross a different hurdle each year in order to continue to the next year of age in the next year. What the long term trends indicate is that many of the particular hurdles of particular heights have moved back to over later ages. ( or stages in the 'life course'). Period based life expectancy estimates are equivalent to assuming that, after a particular year, none of these contour lines move up or down over the Lexis surface, and instead become horizontal. Trends over many decades indicate that this is an implausible projection over the longer term.

A slightly more subtle feature in the SCPs are the sharply rising contours, labelled -3.0 and -3.2 for males and -3.6 for females, which cross vertically up the Lexis surface and over the region 18 <a < 35 and 2000 < t < 2010. These suggest that over the period, and possibly during the early 1990s for females as well, the age-specific mortality rates reduced in Europe at an unprecedented rate. Unlike the gently risking contour lines associated with older ages, which had been continuing to move upwards for decades, the gradient of these contour lines is so steep as to be almost vertical, a level of abruptness which may be suggestive of the kind of statistical artefact that initially concerned us. 

### 6.1.2. CMR - age/year localised 

![short cmr ](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_short_overall_cmr.png)

To explore these sections of the Lexis surface more carefully we draw a new map, narrowed down on 1970 <t < 2010 and 20 < a < 50, and rescaling the contours presented and level shading to the smaller range of age-specific mortality rates within this region. Figure XXX presents this. The contracts between the long-term trends in the age-specific mortality rates at 35 < a < 50, and the abrupt decreases in age-specific mortality at 20 < a < 35 is clear. For example, compare the contour line labelled -3.0 with -3.5 and -3.6 for males, and the contour line labelled -2.7 with -3.0 for males. In both cases, though especially for females, the contour line that crosses the older age region has been continuing upwards to higher ages almost linearly, whereas the younger age contours appear much more abrupt and non-linear, risking vertically, before running parallel with higher adjacent contours.

Another important pattern this 'zoomed in' SCP shows is in the differences between males and females in the early 1990s - for example, look at the contour line labelled -2.8 for males and contract it with the contour labelled -3.2 for females. The male contour line drops abruptly over the years 1987 to 1991, before plateauing for four years, then rising again. The equivalent female contour line perhaps no longer rises at the same rate over this period, but the dip - a moving forward of mortality risks to older ages - is not apparent. The extent to which this overall dip is due to trends in Eastern Europe will be explored later. 

### 6.1.3. PPR long term

![long ppr](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_ppr.png)

Figure xxx shows PPR, presented as value per 1000, for the whole of Europe for 1 <= a <= 90, and 1951 <= t<= 2001. The values over this Lexis surface are more discontinuous than for mortality rates and so a level plot rather than an SCP is used. The magnitude of the maximum value presented is 20, with magnitudes above this level truncated to these limits, so some of the values represented with the darkest shades of red or blue have magnitudes in excess of thse values.

Some immediately identifiable patterns in the data include:

1) period effects in years 1959 and 1956. These indicate strong discontinuities in the data from the preceding years, either due to the introduction of new countries to the data being aggregated, or to changes in the recorde keeping processes within one or more countries in these years. They could also indicate changes in how population and death counts are estimated and enumerated by the HMD. 

**ACTION: Review methods guide and first year of countries in the dataset**


2) An age effect discontinuity at age 80 years, which has become fainter over time. This is an artefact of a different method being used to estimate death counts and population counts from the ages of 80 years and above within the HMD, as historically many countries did not include sufficiently age disaggregated counts above this age. **details of HMD methods here** The reducing intensity of the shades at this age in recent years seems to suggest reduced model dependency for the more recent data, which ould be consistent with improved data quality for older persons over time. 

3) Two apparent cohort effects, appearing as two alternatively colour diagonal streaks running through the top right quarters of the figures. The origin of the first of these cohorts seems to be the year 1981, and the second 1922 **confirm...**) The first indicates that at older ages population counts were consistently less numerous than expected; the second a consistent 'over-count'. **offer possible explanations**

4) A generally 'streaky', vertical appearance to both maps, with vertical bands of reds and blues appearing every few years. These seem to reflect the use of censuses from individual countries to correct population counts. Two prominent streaks are 1963, which is redder than the previous years, and 1971, which is bluer. This suggests that in the first case population counts were adjusted upwards, and in the second case were adjusted downwards, as a result of census data. Another clue of the effect of census corrections is in the localized appearance of some diagonal bands between nearby periods marked by the vertical streaks. For example, between 1975 and 1980 diagonal lines are apparent in middle age. Similar bust stronger diagonal streaks are also apparent during the 1950s. Such diagonal inter period streaks appear to have become less common over time, reflecting both longer numbers of countries being aggregated meaning that the values from a single country are 'washed out' to an extent), and improved quality of record keeping. Within the regional version of the is lattice plot the importance of census corrections can be explored further by comparing the subplots for Northern Europe, which has very good record keeping processes, with Eastern Europe, whose estimates are likely to be more census dependent.


The regions of the surface which are of most interest to us are 1987 <= t <= 2010, and approximately 1 <= a <= 40. The first pattern to notice here is a vertical streak in the year 1988, which for males is blue over 20 <= a <= 40, and red at older ages. After this year a number of other vertical streaks are apparent age years 1990, 1993, and then again in 2004. Unlike earlier vertical streaks which appear linked to population count corrections, these are more localised to particular age ranges, and less clearly localised to single years. The first of these two disruptions, of course, appears near the end and following the collapse of the USSR; and the second wave of disruption follows the eastwards expansion of the EU, granting freedom of labour mobility to an estimate XXX of people in Eastern Europe. For both males and females a horizontal streak is also apparent at age 20. These features make the pattern distinct from those described earlier, and so less likely to be artefacts of individual countries population count corrections. 
We suggest instead they reflect genuinely greater mobility flow velocities within European countries within these years, and in particular among young adults. 


### 6.1.4. PPR age-year localised


![short ppr](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_short_overall_ppr.png)


Figure XXX 'zooms in' on the regions of the Lexis surface where these last few patterns are most apparent, 1970 <= t<= 2011, and 20 <= a <= 50. An SCP is used because overall the surface is less discontinuous than in fig XXX, meaning that the contours can be added and labelled without significantly obscuring the levels themselves. To avoid drawing too much attention to the concourses they have been drawn in with a light gray rather than stronger colour.


The 'zoomed in' PPR figure shows the magnitude of the positive PPR in the 2000s to have been greater than in the 1990s, the 1980s, and most of the 1970s, and to be concentrated amongst young adults. The contour lines are drawn at PPR values two units apart within the range -20 to +20 (i.e. -20, -18, -16, and so on) and so the corresponding PPR values of particular cells can be identified fairly precisely. From the contours we know that the PPR values peaked at a range between +16 and +18 per 1000 for females, aged 22 years, and in 2006; and for males peaked at a value of around 14, in 24-26 year olds, and in 2003. High PPR values are present from around 2004 onwards, mainly until 2008. We can see that after 2008 values still remain at high levels. For example, for females within the age range 2- to 25 years PPR tended to be in the 10-12 range; and for males of the same age range PPR values have been around 2--25. For both sexes, PPR values decrease with age after the peak PPR ages described before. For example, for females in 2006 the rates are highest at slightly above 16 at age 23, then drop to 14 by age 24, to 12 by age 26, to 10 by age 29, 8 by age 32, and to 4 by age 37. For males in the same year PPR was 12 at age 26, 10 at age 30, 8 at age 31, and 4 at age 38. By around the age of 50 years PPR values have reduced close to zero for both sexes. 

A foreshadowing of the large PPR values which occurred from 2004 is seen to have occurred, for both sexes, after the year 1987. PPR values at age 25, for example, are shown to increase to 6 in 1990, then to 8 in 1992, before settling back close to zero from around 1994 onwards. For females the equivalent increases at age 25 years were to 4 in 1990, with again an decrease from the mid 1990s onwards.

Before 1988, PPR values had tended to be around zero, except for the years 1972-4, when they were elevated, peaking above 10 for 23 year old males. **See if another EU expansion **

In the next section we look to see if the two variables we have mapped so far, PPR and log 10 CMR, could be associated, and in particular if there is evidence that high PPR values are linked with reduced CMR values. 


## 6.2. Associations explored using Composite Shaded Contour Plots


As mentioned in section XXX, SCPs involve visual redundancy in the information they present, with the same variable represented both using coloured cells (level plots) and labelled contour lines (contour plots). As the amount of data being conveyed visually is large this visual redundancy is generally useful, as it provides two complementary clues as to true values and patterns to the viewer. However it also means we can represent exactly twice as many points of data within the same image, by having one variable, in our case PPR, represented by colour/shade, and the other variable, in our case log CMR, represented by the contour lines. In this example PPR is better represented by the levelplots because both colour and shade represent something different, the shade indicating a magnitude of difference from zero, and the colour the direction of the difference from zero. However in many other examples the choice about which of two variables to represent using shade/colour, and which to represent using contour lines, may be arbitrary. 

Of particular interest in the CSCPs presented below are general or localised examples of the contour lines appearing to be 'drawn towards' or 'repelled away' from high PPR values. In particular, our motivating concern, that reductions in age-specific mortality could in part be an aftefact of over-counting, which would lead to high positive PPR values, would therefore be signalled by contour lines which appear to be 'repelled by,, i.e. to bend sharply away from, red cells, with the degree of apparent 'repulsion' of the contour lines appearing to be positively related to the darkness of these cells. Conversely, this hypothesis would suggest that the contour lines would appear to be 'attracted to' blue cells. 

### 6.2.1. Long-term CSCP

![long term composite](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_composite.png)

Figure XXX shows the CSCP for all ages up to 90 years and for the years from 1950 to 2011. The contour lines, representing log mortality rates using a base 10 scale, have been placed quite sparsely apart, at intervals of 0.5, because the image is already quite complex, and the total range of age-specific log mortality rates is large given the wide range of ages. However, this resolution of contour lines is still enough to identify some important potential associations between the PPRs and CMRs. Two such associations, in particular, are very clear from this image, and present for both sexes. 

The first of these two patterns is the apparent association between the two nearby PPR 'ridges', which appear as diagonal streaks running diagonally, up and right along the Lexis surface, and reaching, age age 90 years, the year 2006 for the negative PPR streak, and 2010 for the positive PPR streak. As mentioned previously, the blue streak indicates suggests a cohort effect with its origin in 1914, and the red streak a cohort effect with its origin in 1920. **Need to discuss this from a historical/methodological viewpoint** 

Importantly from our perspective, the CMR contour lines appear to be 'disrupted' by the PPR ridges for both sexes, with the red PPR ridges being associated with the contour lines moving downwards, indicating slightly elevated CMRs than would otherwise be expected given broader trends in age-specific mortality; and more speculatively the blue ridge being associated with an opposite effect, a nudging upwards of the contour lines indicating a very slight possible 'positive cohort effect'. The negative cohort effect associated with being born in the wake of the first world war has been discussed at length elsewhere, but the association shown here with ridges in PPR values suggests that the some of this additional apparent excess mortality could be artefactual. 

The second pattern we can clearly see in this image, which seems strong indication that our initial hypothesis was correct, is shown by the routes taken by the -3.5 contour line for females, and the -3.0 contour line (a 1/1000 risk of death in the next year) for males. We can see clearly that for both sexes these contour lines, after moving gradually up to older ages since the 1970s, then move up very abruptly upwards in the early 2000s. Importantly, for both sexes the contour lines appear as if they are 'repelled by' the prominent cluster of red PPR values, associated with younger adults from around 2004 onwards, for both sexes. The abruptness of the rise of this contour, if taken at face value, suggests an unprecedented decrease in the age-specific mortality risk of death for Europeans in the early to mid 2000s, unlike anything observed in at least fifty years previously. The co-occurrence of this apparent rapid drop in age-specific mortality with an unprecedentedly high cluster of PPR values instead provides a strong hint that an artefactual explanation is more plausible. 

### 6.2.2. Localised CSCP

![short term composite](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_short_overall_composite.png)

Figure XXX shows a 'localised' CSCP, focusing on the age region 20 to 50, and the years from 1970 to 2011. As with figure XX, the shading and colour indicates PPR, and the contour lines indicate specific log mortality rates. 

Looking at this figure, we can see again that the PPR peaks in the 2000s appear to be associated with reductions in age specific mortality rates for younger adults. In particular, if we look at the contour in the bottom right quadrant of the male subplot labelled -3.0 , and the contour line labelled -3.5 in the bottom right quadrant of the female subplot, we see that in both subplots these particular contours rise sharply, almost vertically, in the early 2000s, indicating rapid reductions in ASMRs for young adults after this period. Visually, this gives the appearance of the contour lines 'avoiding' the positive PPR peaks.

We can also see evidence that the positive PPR peak for young adults in the 2000s was not the first, and that something similar may have occurred in the years following 1989. In these years there are also vertical bands of positive PPR, though these are smaller in magnitude and less localised than the PPR change which occurred in the 2000s. For males, especially, there is also an indication that these were associated with reductions in ASMRs at younger ages. In particular, we see the contour line labelled -2.9 moving up almost vertically in the male sub-plot. The contour in the equivalent region within the Lexis surface for females, -3.4, shows a similar pattern but the effect is not as strong.

There is also an indication that the positive association is not consistent over time and age. In particular, the positive PPRs for males aged between 30 and 40 was associated with a dip in ASMRs in the early 1990s. The reasons for this will become more apparent when we look at PPRs and ASMRs by regions within Europe. This suggests that if there is an inverse association between PPR and ASMR then it is likely to be a relatively recent phenomena. 

### 6.3.1. Windowed correlation plot

![Overall Corrs](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_overall_corrs.png)


Figure XXX quantifies some of the associations identified in the previous few figures. What is shows is a series of 'windowed correlations', for each 'cell', the Spearman correlation between log ASMRs and PPRs for that cell, and all 'cells' up to six years before and after that cell, and all ages between six years younger and older. In total this means that each cell represents the correlations between 169 pairs of values. This window size of six cells was chosen in order to provide a reasonable compromise between the cell sample size, i.e. the total number of observations used to produce the correlations, and producing correlations that are focused enough to be able to pick up fairly localised effects. The code use to produce these analyses are available with this manuscript, and the effect of different window sizes on the results can be explored.

Figure XXX confirms, but also quantifies, the main apparent association that the previous figures suggested: that a strong negative correlation has existed between PPRs and ASMRs for young adults since the early 2000s. We see this most clearly with the very dark blue patches of cells associated with females in their mid twenties after 2000, and males slightly older. In both cases, these patches peak at above -0.8. We also see that fairly strong negative correlations are also apparent for adults at almost all ages over twenty, after 2000, suggesting that the risk of denominator inflation biasing ASMRs may be a problem at older ages as well. 

We also see some some other important patterns in the data. For example, positive rather than negative associations between PPR and ASMR for female children in the mid 1990s and early 1980s, and age effects, associated with the early to mid twenties, which have been present from before the 1960s, but which are negative for females and positive for males. We point out these patterns not in order to suggest explanations for them, but simply to note that they may warrant further explanation. The figures presented in the next section of this manuscript, presented for each of the regions within Europe, can offer clues about the most likely causes of these and other patterns. 


## 6.4. Discussion of aggregated results

...

# 7. Results within regions

## 7.1 Introduction

In this section we disaggregate the results presented above further, subdividing Europe into four regions - Southern Europe, Northern Europe, Western Europe, and Eastern Europe. Different processes and trends have occurred in each of these regions, and the disaggregation makes it easier to see these differences. Whereas PPRs within Europe as a whole, comprising many countries with migration flows between countries, are indicative of miscounting due to the velocity of migration flows and less than full integration of record keeping systems, PPRs within smaller regions comprising a number of countries, or for a single country or regions within that country, are more likely to be the result of inwards and outwards patterns of migration. By looking at how patterns of positive PPR within one European region coincide with negative PPR within another European region, we can therefore get a clearer sense of the direction and extent of migration flows between these regions, even in the absence of the migration records themselves. 

Lattice plots of CMRs can also tell use about differences in health trajectories between European regions.


## 7.2 SCP lattice, overall

![CMR Lattice ](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_lattice_cmr.png)

Fogire XXX shows the ASMRs for Europe as a whole (left-most column) as well as Eastern Europe, Northern Europe, Southern Europe, and Western Europe. No data in the HMD for Eastern Europe goes back before the late 1950s, but for the other regions at least one country goes back until at least 1950. The same shading and contour line scheme is used for each of the four regions and for both genders, with the same contour lines indicated and labelled on each figure within the lattice. 

As would be expected given the total population sizes in each region as a proportion of the total European population with records available in the HMD, the trends for Europe as a whole most closely match those of Western Europe **Check and add facts about population sizes and countries included here**. The subfigures for Eastern Europe are the msot qualititatively dissimilar to the others, in a number of ways:

1. Unlike in the other regions, the contour lines in Eastern Europe from the ages of 40 onwards tend to be broadly horizontal , or even dipping slightly, over the period, compared with slowing rising contour lines for the other Regions, indicating that the general trends of decreasing ASMRs in the other European regions has not been apparent in Eastern European countries to the same extent. For both males and females, and in particular for males, there is clear evidence instead of a downwards shift in the contours, indicating rapidly increasing ASMRs, at all ages from around 20 years and older, from the early 1990s onwards. 

2. The labelling of the contour lines for Eastern Europe, and the shades, indicates that ASMRs were broadly similar in Eastern Europe to those in the rest of Europe in the early sixties for adults aged around 50 years and older, but were higher at the start of this period for younger adults, and it is in these younger adults that the differences in ASMRs have also increased most greatly. For example, for males the contour labelled -1.5 crosses through around the age of 64 years of age for during the 1960s for both Europe as a whole and Eastern Europe during the 1960s, but after the early 1970s it starts to rise to older ages in Europe as a whole, but to drop to younger ages for males in Eastern Europe. For females we suggest followign the contour labelled -2.0 for both sub-the 'All' and 'Eastern' subfigure: it rises from around the age of 60 years for females in 1960, but then rises to around the age of 64 in Europe as a whole, while staying broadly horizontal, associated with the same age, in Eastern European countries. These differing patterns in ASMRs by gender in Eastern Europe also point to a divergence of ASMR ratios between males and females in Eastern Europe which may be greater than in other European regions. 

3. An absence of a characteristic sharp upwards movement of the contour lines following ASMRs for young adults (between around the ages of 18 and 30 years) in Eastern Europe compared with all other European regions. This is clearest to see by tracking the contours labelled -3.0 for males,and -3.5 for females. Whereas within Western and Southern Europe these contour lines move up sharply in later years in Northern, Southern, and Western Europe, within Eastern Europe no such sharp rise is apparent. 

This final of the three observations brings us to considering differences between the three other European regions - Northern, Southern and Western. Whereas the -3.0 contour for males and the -3.5 contour for females in Europe overall are closest to those for Western Europe, the shape of these rising contour lines are different in the different regions. In Northern Europe, the rises tended to begin around a decade earlier than in Southern and Western Europe, from the early 1990s rather than from the late 1990s or early 2000s. Out of Southern and Western Europe, the contours have appeared to rise most sharply in Western Europe, whereas they have been more gradual and continual in Southern Europe. 

Northern European countries are generally considered to have some of the most accurate population and migration records in European countries, and Southern European countries to have somewhat less accurate records. Finding a fairly quick, but not highly abrupt, increase in the -3.0 and -3.5 contour lines describes above in both of these regions indicates that not all of the rapid increase in ASMRs for young adults can be attributed to denominator inflation and population miscounting. The shape and the patterns of PPR in each of the four regions will be explored next. 

## 7.3 PPR lattice, overall

![PPR Lattice ](https://raw.githubusercontent.com/JonMinton/Population_Age_Residuals/master/Figures/2011_long_lattice_ppr.png)

This figure shows PPR for each of the four European regions. Some patterns identified are as follows:

* The sharp vertical discontinuity associated with the year 1955-56 is shown to be localised within Western European population and death counts. Further disaggregation of PPRs would likely be able to identify the specific or countries that generated this discontinuity, though that is beyond the scope of this paper. 

* The horizontal age-based discontinuity is shown to be present for all European regions except Northern Europe. Again this indicates that Northern European countries have tended to have better quality records than other European countries, and so the population and death count estimates within this region are less dependent on the imputation and extrapolation methods used by HMD researchers. 

* Both Southern and Europe show strong evidence that population estimates are strongly dependent on censuses, with decadal corrections to the population counts apparent in the PPR maps through the broad vertical banding in Eastern and Southern European subfigures. This is particularly clear for the Southern European region, with abrupt changes to the pattern of PPRs apparent in the years 1961-2, 1971-2, 1981-2, and to a slightly lesser extent in the early 1990s and early 2000s. (This may be because one or more of the countries within Southern Europe moved to conducting their censuses in a different year, meaning the disruption was more diffuse over two years). Historically, until the early 1990s, PPR levels tended to closely follow particular age cohorts, as population counts from the previous census were projected forward until the next census. For Eastern Europe, such a banding is clearest during the 1960s decade, but also visible for later years until the late 1980s. 

* After the early 1990s, a qualitatively different pattern can be seen for the PPR for Eastern Europe compared with previous years. PPR rates become negative, indicating either under-counting or out-migration, at almost all ages. As with previous decades, a roughly decadal banding is shown. However unlike for these previous decadal bands, PPR levels follow ages rather than cohorts, leading to a horizontally banded appearance within this broad decadal band, unlike the diagonal banded appearance with the other bands. This suggests, perhaps, that both population and death counts may have been particularly unreliable during the 1990s in Europe, and so population and death count estimates may have been particularly model dependent. 

* Within Western and Northern Europe, two possible waves of in-migration are apparent, both affecting associated with persons aged in their early forties and younger, and concentrated in younger adult ages. A slightly horizontal banding appearance is also seen, particularly for females, indicating that the possible in-migration flows begin in the first two or three years of adulthood. However there are also indications of children in-migration contemporaneously. 