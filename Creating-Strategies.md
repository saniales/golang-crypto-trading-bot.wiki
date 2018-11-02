# Golang Crypto Trading Bot

## Creating Strategies

In this section you will see a brief overview of the `Strategy` and `StrategyModels` implementation, to enable you to to create your own strategies.

### The `StrategyModel` object

This object allows to create custom models for different strategies. It is composed as follows:

``` go
//StrategyModel represents a strategy model used by strategies.
type StrategyModel struct {
	Name     string       // The name of the strategy
	Setup    StrategyFunc // Runs at first setup of the strategy, once.
	TearDown StrategyFunc // Runs when terminating the strategy, once.
	OnUpdate StrategyFunc // Runs at every markets update. Put your logic here.
	OnError  func(error)  // Runs if any error occurs in any other function.
}
```

You can use it as follows:
- in `Setup` pass a function which initializes the status of the strategy. 
- in `TearDown` pass a function which clears the used resources by the strategy.
- in `OnUpdate` pass a function with your strategy logic.
- in `OnError` handle all errors returned from the other functions.

For reference, please see [`watchStrategy`](https://github.com/saniales/golang-crypto-trading-bot/blob/master/examples/watch.go).