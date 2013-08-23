```
<?xml version="1.0"?>
<JinSupRunConfigs buyPrice="1600.00" startTime="300" tradeTime="1000" testing="True">
	<AgentCounts>
	  <FundamentalCount>84</FundamentalCount>
	  <MarketMakerCount>19</MarketMakerCount>
	  <OpporStratCount>120</OpporStratCount>
	  <HFTCount>8</HFTCount>
	  <SmallTraderCount>421</SmallTraderCount>
	  <IntelligentAgentCount>10</IntelligentAgentCount>
	</AgentCounts>
	<!-- The following rates should in seconds -->
	<PoissonArrivalRates>
		<FundamentalArrivalRate>40</FundamentalArrivalRate>
		<MarketMakerArrivalRate>3</MarketMakerArrivalRate>
		<OpporStratArrivalRate>30</OpporStratArrivalRate>
		<HFTArrivalRate>0.35</HFTArrivalRate>
		<SmallTraderArrivalRate>1500</SmallTraderArrivalRate>
	</PoissonArrivalRates>
	<PoissonCancelRates>
		<FundamentalCancelRate>60</FundamentalCancelRate>
		<MarketMakerCancelRate>2</MarketMakerCancelRate>
		<OpporStratCancelRate>40</OpporStratCancelRate>
		<HFTCancelRate>0.4</HFTCancelRate>
		<SmallTraderCancelRate>1000</SmallTraderCancelRate>
	</PoissonCancelRates>
	<PoissonOrderSizeProbabilities>
		<FundamentalSizes>0.55 0.10 0.05 0.05 0.15 0.05 0.05</FundamentalSizes>
		<MarketMakerSizes>0.76 0.06 0.06 0.05 0.07</MarketMakerSizes>
		<OpporStratSizes>0.66 0.16 0.05 0.04 0.03 0.03 0.03</OpporStratSizes>
		<HFTSizes>0.57 0.19 0.04 0.05 0.05 0.05 0.05</HFTSizes>
		<SmallTraderSizes>0.98 0.02</SmallTraderSizes>
	</PoissonOrderSizeProbabilities>
	<!-- Note: The first probability is the probability of making a market order -->
	<PoissonTickProbabilities>
		<FundamentalTicks>0.14 0.27 0.11 0.09 0.07 0.07 0.07 0.05 0.05 0.05 0.03</FundamentalTicks>
		<MarketMakerTicks>0.30 0.18 0.12 0.07 0.06 0.05 0.04 0.04 0.04 0.03 0.07</MarketMakerTicks>
		<OpporStratTicks>0.35 0.20 0.05 0.05 0.05 0.05 0.07 0.05 0.05 0.06 0.04</OpporStratTicks>
		<HFTTicks>0.02 0.15 0.20 0.15 0.15 0.15 0.13 0.05</HFTTicks>
		<SmallTraderTicks>0.20 0.11 0.09 0.07 0.07 0.07 0.07 0.05 0.05 0.10 0.12</SmallTraderTicks>
	</PoissonTickProbabilities>
	<InventoryLimits>
		<MarketMakerInventoryLimit>30</MarketMakerInventoryLimit>
		<OpporStratInventoryLimit>30</OpporStratInventoryLimit>
		<HFTInventoryLimit>150</HFTInventoryLimit>
	</InventoryLimits>
	<!-- In milliseconds -->
	<IntelligentAgentParams>
		<ProfitLogFrequency>600000</ProfitLogFrequency>
		<ThresholdEnable>True</ThresholdEnable>
		<Threshold>100</Threshold>
		<Delay>1000</Delay>
	</IntelligentAgentParams>
	<OpporStratParams>
		<OpporStratNewsFreq>60</OpporStratNewsFreq>
		<InitialBuyProbability>0.50</InitialBuyProbability>
		<MinBuyProbability>0.30</MinBuyProbability>
		<MaxBuyProbability>0.70</MaxBuyProbability>
		<LowerUniformBound>-0.20</LowerUniformBound>
		<UpperUniformBound>0.20</UpperUniformBound>
	</OpporStratParams>
	<BatchParams>
		<BatchModeEnable>True</BatchModeEnable>
		<NumberOfRuns>30</NumberOfRuns>
	</BatchParams>
</JinSupRunConfigs>
```