# Units
For both file formats, the units are as follows.
* Cents: Buy Price
* Seconds: Start time, trade time, and arrival and cancellation rates
* Milliseconds: Intelligent Agent profit logging intervals, delays, act intervals, and opportunistic strategy agent news update intervals.

Note that the first probability specified for `PoissonTickProbabilities` is the probability of making a market order. See [Poisson Trading](https://github.com/uva-financial-engineering/JinSup/wiki/Poisson-Trading) for more details.

# Misc
* `showGui` will show the order book visualization when True.
* `testing` will disable logging except for intelligent agents.

# XML Format

```xml
<?xml version="1.0"?>
<JinSupRunConfigs buyPrice="160000" startTime="10000" tradeTime="20000" testing="False" showGui="True">
    <AgentCounts>
      <FundamentalCount>84</FundamentalCount>
      <MarketMakerCount>19</MarketMakerCount>
      <OpporStratCount>120</OpporStratCount>
      <HFTCount>7</HFTCount>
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
        <OpporStratTicks>0.35 0.20 0.05 0.05 0.05 0.05 0.07 0.05 0.05 0.05 0.03</OpporStratTicks>
        <HFTTicks>0.02 0.15 0.20 0.15 0.15 0.15 0.13 0.05</HFTTicks>
        <SmallTraderTicks>0.20 0.11 0.09 0.07 0.07 0.07 0.07 0.05 0.05 0.10 0.12</SmallTraderTicks>
    </PoissonTickProbabilities>
    <InventoryLimits>
        <MarketMakerInventoryLimit>30</MarketMakerInventoryLimit>
        <OpporStratInventoryLimit>30</OpporStratInventoryLimit>
        <HFTInventoryLimit>150</HFTInventoryLimit>
        <IntelligentAgentInventoryLimit>30</IntelligentAgentInventoryLimit>
    </InventoryLimits>
    <!-- In milliseconds -->
    <IntelligentAgentParams>
        <ProfitLogFrequency>600000</ProfitLogFrequency>
        <ThresholdEnable>True</ThresholdEnable>
        <Threshold>100</Threshold>
        <HalfTickWidth>10</HalfTickWidth>
        <OrderSize>1</OrderSize>
        <ActInterval>1</ActInterval>
        <Delays>1000 500</Delays>
    </IntelligentAgentParams>
    <OpporStratParams>
        <OpporStratNewsFreq>60000</OpporStratNewsFreq>
        <InitialBuyProbability>0.50</InitialBuyProbability>
        <MinBuyProbability>0.30</MinBuyProbability>
        <MaxBuyProbability>0.70</MaxBuyProbability>
        <LowerUniformBound>-0.20</LowerUniformBound>
        <UpperUniformBound>0.20</UpperUniformBound>
    </OpporStratParams>
</JinSupRunConfigs>
```

# JSON Format
```json
{
  "JinSupRunConfigs": {
    "buyPrice": 160000,
    "startTime": 10000,
    "tradeTime": 20000,
    "testing": false,
    "showGui": true,
    "AgentCounts": {
      "FundamentalCount": 84,
      "MarketMakerCount": 19,
      "OpporStratCount": 120,
      "HFTCount": 7,
      "SmallTraderCount": 421,
      "IntelligentAgentCount": 10
    },
    "PoissonArrivalRates": {
      "FundamentalArrivalRate": 40,
      "MarketMakerArrivalRate": 3,
      "OpporStratArrivalRate": 30,
      "HFTArrivalRate": 0.35,
      "SmallTraderArrivalRate": 1500
    },
    "PoissonCancelRates": {
      "FundamentalCancelRate": 60,
      "MarketMakerCancelRate": 2,
      "OpporStratCancelRate": 40,
      "HFTCancelRate": 0.4,
      "SmallTraderCancelRate": 1000
    },
    "PoissonOrderSizeProbabilities": {
      "FundamentalSizes": [
        0.55,
        0.10,
        0.05,
        0.05,
        0.15,
        0.05,
        0.05
      ],
      "MarketMakerSizes": [
        0.76,
        0.06,
        0.06,
        0.05,
        0.07
      ],
      "OpporStratSizes": [
        0.66,
        0.16,
        0.05,
        0.04,
        0.03,
        0.03,
        0.03
      ],
      "HFTSizes": [
        0.57,
        0.19,
        0.04,
        0.05,
        0.05,
        0.05,
        0.05
      ],
      "SmallTraderSizes": [
        0.98,
        0.02
      ]
    },
    "PoissonTickProbabilities": {
      "FundamentalTicks": [
        0.14,
        0.27,
        0.11,
        0.09,
        0.07,
        0.07,
        0.07,
        0.05,
        0.05,
        0.05,
        0.03
      ],
      "MarketMakerTicks": [
        0.30,
        0.18,
        0.12,
        0.07,
        0.06,
        0.05,
        0.04,
        0.04,
        0.04,
        0.03,
        0.07
      ],
      "OpporStratTicks": [
        0.35,
        0.20,
        0.05,
        0.05,
        0.05,
        0.05,
        0.07,
        0.05,
        0.05,
        0.05,
        0.03
      ],
      "HFTTicks": [
        0.02,
        0.15,
        0.20,
        0.15,
        0.15,
        0.15,
        0.13,
        0.05
      ],
      "SmallTraderTicks": [
        0.20,
        0.11,
        0.09,
        0.07,
        0.07,
        0.07,
        0.07,
        0.05,
        0.05,
        0.10,
        0.12
      ]
    },
    "InventoryLimits": {
      "MarketMakerInventoryLimit": 30,
      "OpporStratInventoryLimit": 30,
      "HFTInventoryLimit": 150,
      "IntelligentAgentInventoryLimit": 30
    },
    "IntelligentAgentParams": {
      "ProfitLogFrequency": 600000,
      "ThresholdEnable": true,
      "Threshold": 100,
      "HalfTickWidth": 10,
      "OrderSize": 1,
      "ActInterval": 1,
      "Delays": [
        1000,
        500
      ]
    },
    "OpporStratParams": {
      "OpporStratNewsFreq": 60000,
      "InitialBuyProbability": 0.50,
      "MinBuyProbability": 0.30,
      "MaxBuyProbability": 0.70,
      "LowerUniformBound": -0.20,
      "UpperUniformBound": 0.20
    }
  }
}
```