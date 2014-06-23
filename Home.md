# <a href="https://github.com/bevry/designs/tree/master/chainy" title="Open chainy logo source &amp; license information"><img src="https://raw.githubusercontent.com/bevry/designs/master/chainy/chainy-logo.png" alt="ChainyJS Logo" height="30px"/></a> ChainyJS

Use the sidebar on the right to navigate.

---

Chainy is a chainable data pipeline, it's like jQuery but for data.

It enables you to create a chain, give it some data, then use functions on the chain to work with the data, just like how jQuery works with DOM elements, except Chainy works with any data type.

The functions on the chains are npm packages, which are required. If you are running node v0.11+, they are even installed automatically when you require them and they don't exist. This allows you to create your own extensions, publish them, and share them with others. It's a common practice.

It enables you to apply chainable actions on a piece of a data. So instead of passing a piece of data around to many different functions, instead you have one piece of data that you modify by chained functions.
