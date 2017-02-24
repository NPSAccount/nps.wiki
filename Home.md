<html>
  <head>
    <!--Load the AJAX API-->
    <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
    <script type="text/javascript">
     var data;
     var chart;
	
     google.charts.load("current", {packages:['corechart']});
     google.charts.setOnLoadCallback(drawChartC);
     google.charts.setOnLoadCallback(drawChartE);
     google.charts.setOnLoadCallback(drawChartG);

     function handleSampleDataQueryResponseC(response) {

        if (response.isError()) {
        	alert('Error in query: ' + response.getMessage() + ' ' + response.getDetailedMessage());
        	return;
      	}
      	
        var options = {
          title: 'NPS Tier One Performance CORPORATE DEBT FUNDS - BONDS',
          hAxis: {
             title: 'DATE',
             format:'MMM d, y',
             minorGridlines: {
  				color: '#33', count: 6
  			}
          },
          vAxis: {
            title: 'NAV Value',
            titleTextStyle: {
    			color: '#FF0000'
  			},
  			gridlines: {
  				color: '#33', count: 8
  			}	
          },
          format:'decimal',
          backgroundColor: '#f1f8e9',
          selectionMode: 'multiple',
          tooltip: {trigger: 'auto'},
          aggregationTarget: 'category',
          legend: { position: 'right' },
        };
        
        var data = response.getDataTable();
      	var chart = new google.visualization.LineChart(document.getElementById('chart_div_C'));
      	chart.draw(data, options);
     }
      
     function drawChartC() {
        var queryString = encodeURIComponent('SELECT A, B');

        var query = new google.visualization.Query(
          'https://docs.google.com/spreadsheets/d/1UAtP443yt82gVjHOB7UzaW16K4WwCipRZ682ljS3l5E/gviz/tq?range=A1:B1000&headers=1&sheet=C&tq=' + queryString);
      
      	query.send(handleSampleDataQueryResponseC);
     }
     
     function handleSampleDataQueryResponseE(response) {

        if (response.isError()) {
        	alert('Error in query: ' + response.getMessage() + ' ' + response.getDetailedMessage());
        	return;
      	}
      	
        var options = {
          title: 'NPS Tier One Performance EQUITY FUNDS - STOCKS',
          hAxis: {
             title: 'DATE',
             format:'MMM d, y',
             minorGridlines: {
  				color: '#33', count: 6
  			}
          },
          vAxis: {
            title: 'NAV Value',
            titleTextStyle: {
    			color: '#FF0000'
  			},
  			gridlines: {
  				color: '#33', count: 8
  			}	
          },
          format:'decimal',
          backgroundColor: '#f1f8e9',
          selectionMode: 'multiple',
          tooltip: {trigger: 'auto'},
          aggregationTarget: 'category',
          legend: { position: 'right' },
        };
        
        var data = response.getDataTable();
      	var chart = new google.visualization.LineChart(document.getElementById('chart_div_E'));
      	chart.draw(data, options);
     }
      
     function drawChartE() {
        var queryString = encodeURIComponent('SELECT A, B');

        var query = new google.visualization.Query(
          'https://docs.google.com/spreadsheets/d/1UAtP443yt82gVjHOB7UzaW16K4WwCipRZ682ljS3l5E/gviz/tq?range=A1:B1000&headers=1&sheet=E&tq=' + queryString);
      
      	query.send(handleSampleDataQueryResponseE);
     }
     
     function handleSampleDataQueryResponseG(response) {

        if (response.isError()) {
        	alert('Error in query: ' + response.getMessage() + ' ' + response.getDetailedMessage());
        	return;
      	}
      	
        var options = {
          animation:{
             duration: 1000,
             easing: 'out',
          },
          title: 'NPS Tier One Performance GOVERNMENT SECURITIES - SENSITIVE TO INTEREST RATE MOVEMENTS',
          hAxis: {
             title: 'DATE',
             format:'MMM d, y',
             minorGridlines: {
  				color: '#33', count: 6
  			}
          },
          vAxis: {
            title: 'NAV Value',
            titleTextStyle: {
    			color: '#FF0000'
  			},
  			gridlines: {
  				color: '#33', count: 8
  			}	
          },
          format:'decimal',
          backgroundColor: '#f1f8e9',
          selectionMode: 'multiple',
          tooltip: {trigger: 'auto'},
          aggregationTarget: 'category',
          legend: { position: 'right' },
        };
        
        var data = response.getDataTable();
      	var chart = new google.visualization.LineChart(document.getElementById('chart_div_G'));
      	chart.draw(data, options);
     }
      
     function drawChartG() {
        var queryString = encodeURIComponent('SELECT A, B');

        var query = new google.visualization.Query(
          'https://docs.google.com/spreadsheets/d/1UAtP443yt82gVjHOB7UzaW16K4WwCipRZ682ljS3l5E/gviz/tq?range=A1:B1000&headers=1&sheet=G&tq=' + queryString);
      
      	query.send(handleSampleDataQueryResponseG);
     }
     
    </script>
  </head>
  <body>
    <!--Div that will hold the pie chart-->
    <div id="chart_div_C" style="width: 1350px; height: 400px"></div>
    <div id="chart_div_E" style="width: 1350px; height: 400px"></div>
    <div id="chart_div_G" style="width: 1350px; height: 400px"></div>
  </body>
</html>