# Upgrade the work log scripts from 0.25.3 to 0.25.4

`01MB8VKN02Q3M1PPP6ZEMS07XR` · task/ops · **done**

Version 0.25.3 can lose an open conflict when two branches each compact the same item, and it cannot read the summary that summarize-archive writes, so it can strip the status, parent and kind from a summarized item.
