Data:

Layout:

``` yaml
{
  "font": {
    "color": "darkgrey"
  },
  "paper_bgcolor": "rgba(0,0,0,0)",
  "plot_bgcolor": "rgba(0,0,0,0)",
  "margin": {
    "t": 30,
    "b": 20
  },
  "updatemenus": [
    {
      "buttons": [
        {"method": "animate","args": [["sine"]],"label": "sine"},
        {"method": "animate","args": [["cosine"]],"label": "cosine"},
        {"method": "animate","args": [["circle"]],"label": "circle"}
      ]
    }
  ]
}
```
Config (Default):
```yaml
{
  "displayModeBar": false
}
```

Script:
```javascript
console.log(data)

var frames = [
  {name: 'sine', data: [{x: [], y: []}]},
  {name: 'cosine', data: [{x: [], y: []}]},
  {name: 'circle', data: [{x: [], y: []}]},
];

var n = 100;
for (var i = 0; i < n; i++) {
  var t = i / (n - 1) * 2 - 1;

  // A sine wave:
  frames[0].data[0].x[i] = t * Math.PI;
  frames[0].data[0].y[i] = Math.sin(t * Math.PI);

  // A cosine wave:
  frames[1].data[0].x[i] = t * Math.PI;
  frames[1].data[0].y[i] = Math.cos(t * Math.PI);

  // A circle:
  frames[2].data[0].x[i] = Math.sin(t * Math.PI);
  frames[2].data[0].y[i] = Math.cos(t * Math.PI);
}

var trace = {
  x: frames[0].data[0].x,
  y: frames[0].data[0].y,
  line: {simplify: false},
};

return {data:[trace],layout:{title:'My Chart'},frames:frames};
```

Result:

![frames](https://user-images.githubusercontent.com/12472719/116399868-ac228100-a829-11eb-8f22-ccbf6b330016.gif)
