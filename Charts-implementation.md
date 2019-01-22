All charts configurations copy the values from ```DEFAULT_CONFIG``` constant located in ```shared/const/default-config.constant.ts```

```TypeScript
let config = JSON.parse(JSON.stringify(DEFAULT_CONFIG));
```

It contains the default properties needed for all graphs

```TypeScript
export var DEFAULT_CONFIG = {
	data: {},
	rawLabels: {},
	functions: [],
	type: 'line',
	options: {
		responsive: true,
		maintainAspectRatio: true,
		layout: {
		    padding: {
		        left: 0,
		        right: 0,
		        top: 0,
		        bottom: 0
		    }
        },
		legend: {
			display: false,
			labels: {
				boxWidth: 0
			}
		},
		tooltips: {
			enabled: false
		},
		hover: {
			mode: 'nearest',
			intersect: true
		},
		annotation: {},
		scales: {
			xAxes: [{
				display: false,
				gridLines: {
	                color: "rgba(0, 0, 0, 0)",
				},
				scaleLabel: {
					display: false,
				},
				ticks: {}
			}],
			yAxes: [{
				display: true,
				gridLines: {
	                color: "rgba(0, 0, 0, 0)",
				},
				scaleLabel: {
					display: false,
				},
				ticks: {}
			}]
		}
	}
}
```

Allowing to only change the properties that does change depending on each graph type, saving lines of code and improving readability. you might still see some long files though, no constant was made for annotations.

usage:
```TypeScript
config.data = {
	labels: this.viewersLabels.map(value => {
		return this.timestampUtils.toShortDate(value);
	}),
	datasets: [{
		lineTension: 0,
		label: '',
		data: this.viewersData,
		fill: false,
		borderColor: '#E65F00',
		pointRadius: 0,
		pointHoverRadius: 0
	}]
};
```

Graph components are bonded to ```composite-graph-component.ts```, which is responsible for fetching and binding the data to it's childs, then each child implements ```OnChanges LyfeCycle Hook``` to listen for changes and re-render the graphs with the new that comes form it's parent, destroying the last chart context and creating a new instance with the same past configuration but different data.  

code as explained (fraction): 

```TypeScript
ngOnChanges(changes: { [propName: string]: SimpleChange }) {
    	this.initializeGraph();
}

private initializeGraph() {
	
	if (this.viewersChart) {
		this.viewersChart.destroy();
	}
```

```composite-graph-view.component.html``` binding data to it's childs

```HTML
<div class="row">
    <div class="col-12">
        <div class="big-graph">
            <capacity-offload *ngIf="capacityOffloadData && maxCdn && maxP2p" 
            		      class="big-graph" 
            		      [(p2pData)]="p2pData" 
            		      [(p2pLabels)]="p2pLabels" 
            		      [(cdnData)]="cdnData" 
            		      [(cdnLabels)]="cdnLabels" 
            		      [(maxCdn)]="maxCdn" 
            		      [(maxP2p)]="maxP2p">
            </capacity-offload>
        </div>
    </div>
</div>
<div class="row">
    <div class="col-12">
        <div class="big-graph">
            <concurrent-viewers *ngIf="viewersData && viewersLabels" 
            			class="big-graph" 
            			[viewersData]="viewersData" 
            			[viewersLabels]="viewersLabels">
            </concurrent-viewers>
        </div>
    </div>
</div>
<footer *ngIf="viewersData && viewersLabels && capacityOffloadData && maxCdn && maxP2p" 
	[(p2pData)]="p2pData" 
	[(p2pLabels)]="p2pLabels" 
	[(cdnData)]="cdnData" 
	[(cdnLabels)]="cdnLabels" 
	[(maxCdn)]="maxCdn" 
	[(maxP2p)]="maxP2p" 
	[(viewersData)]="viewersData"  
	[(viewersLabels)]="viewersLabels">
</footer>
```