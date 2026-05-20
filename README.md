Ethan Pham
1. I would fit the Recipe project tests (#1) within a GitHub action whenever code is pushed. It's good hygiene to check that the code meets these tests whenever I try to move it to the repo, and the automation makes it less of a headache than running locally. Running them after development is completed leaves too long of a timeframe without testing, which may result in a large amount of bugs we tackle at once (when we'd rather deal with them incrementally).
2. No. Use a unit test for isolated function testing.
3. Navigation mode records metrics for the page right after it loads, but it's unable to test for interactions/content changes with the page. Snapshot mode records these metric at a given moment (not necessarily right after load), which is good for checking accessibility issues, but it can't test DOM changes or JavaScript efficiency.
4. One change we could make is reducing the length of the "maximum critical path" to reduce latency, which we could do by reducing filesizes (maybe cut down .css or .js filesize). We can also optimize the viewport for mobile efficiency, which will speed up tap interactions (perhaps by setting viewport and width in the html). Lastly, we could add meta descriptions, which would make our page more searchable.




