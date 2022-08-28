1. install chart.js type `npm install chart.js`
2. install chartjs plugin datalabels type `npm install chartjs-plugin-datalabels --save` this is to enable the label on the chart data
3. use the libraries by importing them in the app
```vue
import Chart from "chart.js/auto";
import ChartDataLabels from "chartjs-plugin-datalabels";
```
4. Create the chart
```vue
<div class="input-group">
   <div style="width: 300px; height: 200px">
        <canvas id="jobPieChart"></canvas>
   </div>
   <div style="margin-left: 10px; width: 600px; height: 200px">
        <canvas id="jobBarChart"></canvas>
   </div>
</div>
```
```vue
createPieChart() {
      const self = this;
      this.jobs.forEach(function (item) {
        self.chartLabels.push(item.employeeName);
        self.chartData.push(item.jobContent);
      });
      const ctx = document.getElementById("jobPieChart");
      const data = {
        labels: self.chartLabels,
        datasets: [
          {
            label: "Result",
            data: self.chartData,
            borderColor: "black",
            borderWidth: 1,
            backgroundColor: ["pink", "lightyellow", "lightblue", "lightgreen"],
          },
        ],
      };
      const config = {
        type: "doughnut",
        data: data,
        options: {
          responsive: true,
          plugins: {
            datalabels: {
              color: "black",
              textAlign: "center",
              font: {
                weight: "bold",
                size: 16,
              },
            },
          },
        },
      };
      Chart.register(ChartDataLabels);
      const jobChart = new Chart(ctx, config);
      jobChart;
      this.createBarChart();
    },
    createBarChart() {
      const self = this;
      self.chartLabels = [];
      self.chartData = [];
      this.jobs.forEach(function (item) {
        self.chartLabels.push(item.employeeName);
        self.chartData.push(item.jobContent);
      });
      const ctx = document.getElementById("jobBarChart");
      const data = {
        labels: self.chartLabels,
        datasets: [
          {
            label: ja.Case,
            data: self.chartData,
            borderColor: "black",
            borderWidth: 1,
            backgroundColor: ["pink", "lightyellow", "lightblue", "lightgreen"],
          },
        ],
      };
      const config = {
        type: "bar",
        data: data,
        options: {
          responsive: true,
          plugins: {
            datalabels: {
              color: "black",
              textAlign: "center",
              font: {
                weight: "bold",
                size: 16,
              },
            },
          },
        },
      };
      const jobBarChart = new Chart(ctx, config);
      jobBarChart;
    },
```
