# Part 5: Building a Portable JavaScript Object for MySqlBackup.NET Progress Reporting Widget

**Main Content:**

* [Part 1-1: Introduction of Progress Reporting with MySqlBackup.NET in WinForms](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Introduction-of-Progress-Reporting-with-MySqlBackup.NET-in-WinForms)
* [Part 1-2: Detailed WinForms Walkthrough - Progress Reporting with MySqlBackup.NET](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Detailed-WinForms-Walkthrough-%E2%80%90-Progress-Reporting-with-MySqlBackup.NET)
* [Part 2: Progress Reporting in Web Application using HTTP Request/API Endpoint](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Progress-Reporting-in-Web-Application-using-HTTP-Request-API-Endpoint)
* [Part 3: Progress Reporting in Web Application using Web Socket/API Endpoint](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Using-Web-Socket-to-Do-Real%E2%80%90Time-Progress-Report)
* [Part 4: Progress Reporting in Web Application using Server-Sent Events (SSE)](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Progress-Reporting-in-Web-Application-using-Server%E2%80%90Sent-Events-(SSE))
* [Part 5: Building a Portable JavaScript Object for MySqlBackup.NET Progress Reporting Widget](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Building-a-Portable-JavaScript-Object-for-MySqlBackup.NET-Progress-Reporting-Widget)
* *[(old doc) Progress Reporting with MySqlBackup.NET](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Progress-Reporting-with-MySqlBackup.NET)*

----

This is a continous part of the series of doing progress reporting with MySqlBackup.NET. Consider this as the part 2.

Read more about the foundation of progress reporting at: [Progress Reporting with MySqlBackup.NET](https://github.com/MySqlBackupNET/MySqlBackup.Net/wiki/Progress-Reporting-with-MySqlBackup.NET) - _Consider this article as part 1_

Portable Javascript Object, by packing the UI and Javascript in a single object, then it will become a reusable component everywhere.

Frontend Demo: [ProgressReport2-3.aspx](https://github.com/MySqlBackupNET/MySqlBackup.Net/blob/master/source%20code/TestDebugASPNET/pages/ProgressReport2-3.aspx)

It will as easy as this:

```javascript
<link href="/ProgressReportWidget/css/steampunk.css" rel="stylesheet" />
<script src="/ProgressReportWidget/ProgressReportWidget.js"></script>

<div id="backup-widget"></div>

<script>
    // and you just need one line
    MySqlBackupProgress.init(newWidget.id, { apiUrl: "/apiBackup", widgetId: 1});
</script>
```

Example of widget creation with callbacks:

```javascript
MySqlBackupProgress.init('backup-widget', {
    apiUrl: '/apiBackup',
    widgetId: 1,
    onComplete: (data) => {
        console.log('Backup completed!', data.FileName);
    },
    onError: (error) => {
        alert('Backup failed: ' + error);
    }
});
```

And just that one line will create this widget with action buttons:

steampunk.css

![widget-backup-process-steampunk.png](https://github.com/MySqlBackupNET/MySqlBackup.Net/blob/master/wiki/widget-backup-process-steampunk.png)

hud.css

![widget-backup-process-hud.png](https://github.com/MySqlBackupNET/MySqlBackup.Net/blob/master/wiki/widget-backup-process-hud.png)

## How to Make a Portable Javascript Object of MySqlBackup Progress Widget

First, assume that we have already build a backend api, which is:

```
/apiBackup
```

And this is the backend C# task handler:

```csharp
public partial class apiBackup : System.Web.UI.Page
{
    static ConcurrentDictionary<int, ProgressReportTask> dicTask = new ConcurrentDictionary<int, ProgressReportTask>();

    protected void Page_Load(object sender, EventArgs e)
    {
        string action = (Request["action"] + "").ToLower();

        switch (action)
        {
            case "backup":
                Backup();
                break;
            case "restore":
                Restore();
                break;
            case "stoptask":
                StopTask();
                break;
            case "gettaskstatus":
                GetTaskStatus();
                break;
        }
    }

    void Backup()
    {
        ...
    }

    void Restore()
    {
        ...
    }

    void StopTask()
    {
        ...
    }

    void GetTaskStatus()
    {
        ...
    }
}
```

The basic structure of the portable javascript object:

```javascript
(function (window) {
    'use strict';

    const MySqlBackupProgress = {

        init(containerId, options = {}) {
            const widget = this.create();
            return widget.init(containerId, options);
        },

        create() {

            // MySqlBackupProgress Portable Widget
            const MySqlBackupProgressWidget = {
                // Default configuration
                config: {
                    widgetId: 0,
                    apiUrl: '',
                    updateInterval: 1000,
                    fastUpdateInterval: 100,
                    container: null,
                    onComplete: null,
                    onError: null,
                    onProgress: null
                },

                // Internal state
                state: {
                    taskId: 0,
                    apiCallId: 0,
                    intervalTimer: null,
                    intervalMs: 1000,
                    elements: {}
                },

                // Initialize the widget
                init(containerId, options = {}) {
                    // Merge options with defaults
                    this.config = { ...this.config, ...options };
                    this.config.container = document.getElementById(containerId);

                    if (!this.config.container) {
                        console.error('MySqlBackupProgress: Container element not found:', containerId);
                        return false;
                    }

                    // Create the widget
                    this.render();
                    this.bindEvents();

                    return this;
                },

                // Render the widget HTML
                render() {
                    const html = `
                        <div class="div_task_status">
                            <h2>MySQL Backup Progress</h2>

                            <div class="progress_bar_container">
                                <div class="progress_bar_indicator" id="progress_bar_indicator-${this.config.widgetId}">
                                    <span class="labelPercent" id="labelPercent-${this.config.widgetId}">0%</span>
                                </div>
                            </div>
                            
                            <div class="mbp-controls">
                                <button type="button" id="mbp-btn-backup-${this.config.widgetId}">Backup</button>
                                <button type="button" id="mbp-btn-restore-${this.config.widgetId}">Restore</button>
                                <button type="button" id="mbp-btn-stop-${this.config.widgetId}">Stop</button>
                                <input type="file" id="mbp-file-restore-${this.config.widgetId}" accept=".sql,.zip" />
                            </div>
                            
                            ....

                            // write the full html block here
                            
                            ....

                        </div>
                    `;

                    this.config.container.innerHTML = html;

                    // Cache element references
                    this.state.elements = {
                        progressBar: document.getElementById(`progress_bar_indicator-${this.config.widgetId}`),
                        percent: document.getElementById(`labelPercent-${this.config.widgetId}`),
                        
                        ....
                        
                        // cache all the elements here....
                        
                        ....
                    };
                },

                // Bind events to the buttons
                bindEvents() {
                    document.getElementById(`mbp-btn-backup-${this.config.widgetId}`).addEventListener('click', () => this.backup());
                    document.getElementById(`mbp-btn-restore-${this.config.widgetId}`).addEventListener('click', () => this.restore());
                    document.getElementById(`mbp-btn-stop-${this.config.widgetId}`).addEventListener('click', () => this.stopTask());
                },

                async fetchData(formData) {
                    ...
                },

                async backup() {
                    ....
                },

                async restore() {
                    ....
                },

                async stopTask() {
                    ....
                },

                async fetchStatus() {
                    ....
                },

                updateUI(data) {
                    ....
                },

                startMonitoring() {
                    ....
                },

                stopMonitoring() {
                    ....
                },

                resetUI() {
                    ....
                },

                showError(message) {
                    ....
                }
            };

            return MySqlBackupProgressWidget;
        }

    };

    // Expose to global scope
    window.MySqlBackupProgress = MySqlBackupProgress;

})(window);
```

Now, we'll just need to fill in the blanks. Below are some portions of the code just for demonstration of the idea of making a portable JavaScript object. For the full working source code, please visit the following page:

[github - ProgressReportWidget2-3.js](https://github.com/MySqlBackupNET/MySqlBackup.Net/blob/master/source%20code/TestDebugASPNET/cssjs/ProgressReportWidget2-3.js)

CSS Style:

[github - widget css stylesheet](https://github.com/MySqlBackupNET/MySqlBackup.Net/tree/master/source%20code/TestDebugASPNET/cssjs/MySqlBackup-Progress-Widget-Theme)

## Core functions within the portable object:

* render()
* backup()
* restore()
* stoptask()
* fetchStatus()
* updateUI()
* resetUI()
* startMonitoring()
* stopMonitoring()
* showError(message)

As the main concept of the javascript functions have already been discussed in details in part 1. So, we'll go very fast from now, you're ready? You follow? Okay, let's go!

### render()

```javascript
render() {
    const html = `
        <div class="div_task_status">
            <h2>MySQL Backup Progress</h2>

            <div class="progress_bar_container">
                <div class="progress_bar_indicator" id="progress_bar_indicator-${this.config.widgetId}">
                    <span class="labelPercent" id="labelPercent-${this.config.widgetId}">0%</span>
                </div>
            </div>

            <div class="mbp-controls">
                <button type="button" id="mbp-btn-backup-${this.config.widgetId}">Backup</button>
                <button type="button" id="mbp-btn-restore-${this.config.widgetId}">Restore</button>
                <button type="button" id="mbp-btn-stop-${this.config.widgetId}">Stop</button>
                <input type="file" id="mbp-file-restore-${this.config.widgetId}" accept=".sql,.zip" />
            </div>

            <table>
                <tr>
                    <td>Task ID</td>
                    <td><span id="mbp-task-id-${this.config.widgetId}">--</span></td>
                </tr>
                <tr>
                    <td>Status</td>
                    <td id="mbp-status-cell-${this.config.widgetId}">
                        <span id="mbp-status-${this.config.widgetId}">Ready</span>
                        <span id="mbp-status-msg-${this.config.widgetId}"></span>
                    </td>
                </tr>
                <tr>
                    <td>Time</td>
                    <td>
                        Start: <span id="mbp-time-start-${this.config.widgetId}">--</span>
                        End: <span id="mbp-time-end-${this.config.widgetId}">--</span>
                        Duration: <span id="mbp-time-duration-${this.config.widgetId}">--</span>
                    </td>
                </tr>
                <tr>
                    <td>File</td>
                    <td>
                        <span id="mbp-filename-${this.config.widgetId}">--</span><br>
                        SHA256: <span id="mbp-sha256-${this.config.widgetId}">--</span>
                    </td>
                </tr>
                <tr>
                    <td>Current Table</td>
                    <td>
                        <span id="mbp-table-name-${this.config.widgetId}">--</span>
                        (<span id="mbp-table-index-${this.config.widgetId}">--</span> / <span id="mbp-table-total-${this.config.widgetId}">--</span>)
                    </td>
                </tr>
                <tr>
                    <td>All Tables Rows</td>
                    <td>
                        <span id="mbp-rows-current-${this.config.widgetId}">--</span> / <span id="mbp-rows-total-${this.config.widgetId}">--</span>
                    </td>
                </tr>
                <tr>
                    <td>Current Table Rows</td>
                    <td>
                        <span id="mbp-table-rows-current-${this.config.widgetId}">--</span> / <span id="mbp-table-rows-total-${this.config.widgetId}">--</span>
                    </td>
                </tr>
                <tr>
                    <td>Total Bytes</td>
                    <td>
                        <span id="mbp-bytes-current-${this.config.widgetId}">--</span> / <span id="mbp-bytes-total-${this.config.widgetId}">--</span>
                    </td>
                </tr>
            </table>
        </div>
    `;

    this.config.container.innerHTML = html;

    // Cache element references
    this.state.elements = {
        progressBar: document.getElementById(`progress_bar_indicator-${this.config.widgetId}`),
        percent: document.getElementById(`labelPercent-${this.config.widgetId}`),
        fileRestore: document.getElementById(`mbp-file-restore-${this.config.widgetId}`),
        taskId: document.getElementById(`mbp-task-id-${this.config.widgetId}`),
        status: document.getElementById(`mbp-status-${this.config.widgetId}`),
        statusMsg: document.getElementById(`mbp-status-msg-${this.config.widgetId}`),
        statusCell: document.getElementById(`mbp-status-cell-${this.config.widgetId}`),
        timeStart: document.getElementById(`mbp-time-start-${this.config.widgetId}`),
        timeEnd: document.getElementById(`mbp-time-end-${this.config.widgetId}`),
        timeDuration: document.getElementById(`mbp-time-duration-${this.config.widgetId}`),
        filename: document.getElementById(`mbp-filename-${this.config.widgetId}`),
        sha256: document.getElementById(`mbp-sha256-${this.config.widgetId}`),
        tableName: document.getElementById(`mbp-table-name-${this.config.widgetId}`),
        tableIndex: document.getElementById(`mbp-table-index-${this.config.widgetId}`),
        tableTotal: document.getElementById(`mbp-table-total-${this.config.widgetId}`),
        rowsCurrent: document.getElementById(`mbp-rows-current-${this.config.widgetId}`),
        rowsTotal: document.getElementById(`mbp-rows-total-${this.config.widgetId}`),
        tableRowsCurrent: document.getElementById(`mbp-table-rows-current-${this.config.widgetId}`),
        tableRowsTotal: document.getElementById(`mbp-table-rows-total-${this.config.widgetId}`),
        bytesCurrent: document.getElementById(`mbp-bytes-current-${this.config.widgetId}`),
        bytesTotal: document.getElementById(`mbp-bytes-total-${this.config.widgetId}`)
    };
}
```

### backup()

```javascript
async backup() {

    this.resetUI();

    const formData = new FormData();
    formData.append('action', 'backup');

    const result = await this.fetchData(formData);

    if (result.ok) {
        this.state.taskId = result.thisTaskid;
        this.state.intervalMs = 1000;
        this.startMonitoring();
        showGoodMessage("Success", "Backup Task Begin");
    } else {
        showErrorMessage("Error", result.errMsg);
    }
},
```

### restore()

```javascript
async restore() {
    this.resetUI();

    if (!this.state.elements.fileRestore.files || this.state.elements.fileRestore.files.length === 0) {
        showErrorMessage("Error", "Please select a file to restore");
        return;
    }

    const formData = new FormData();
    formData.append('action', 'restore');
    formData.append('fileRestore', this.state.elements.fileRestore.files[0]);

    const result = await this.fetchData(formData);

    if (result.ok) {
        this.state.taskId = result.thisTaskid;
        this.state.intervalMs = 1000;
        this.startMonitoring();
        showGoodMessage("Success", "Restore Task Begin");
    } else {
        showErrorMessage("Error", result.errMsg);
    }
},
```

### stopTask()

```javascript
async stopTask() {
    if (!this.state.taskId || this.state.taskId === 0) {
        showErrorMessage("Error", "No active task to stop");
        return;
    }

    const formData = new FormData();
    formData.append("action", "stoptask");
    formData.append("taskid", this.state.taskId);

    const result = await this.fetchData(formData);

    if (result.ok) {
        showGoodMessage("The task is being called to stop.");
    } else {
        showErrorMessage("Error", result.errMsg);
        this.stopMonitoring();
    }
},
```

### fetchStatus()

```javascript
async fetchStatus() {
    this.state.apiCallId++;

    const formData = new FormData();
    formData.append('action', 'gettaskstatus');
    formData.append('taskid', this.state.taskId);
    formData.append('apicallid', this.state.apiCallId);

    const result = await this.fetchData(formData);

    if (result.ok) {
        if (result.jsonObject.ApiCallIndex != this.state.apiCallId) {
            // late echo response - ignore
            return;
        }

        console.log("before updateUIValues");
        console.log(result.jsonObject);
        this.updateUI(result.jsonObject);
    } else {
        showErrorMessage("Error", result.errMsg);
        this.stopMonitoring();
    }
},
```


### updateUI()

```javascript
updateUI(data) {
    // Optimize update frequency when task starts
    if (data.PercentCompleted > 0 && this.state.intervalMs === this.config.updateInterval) {
        this.state.intervalMs = this.config.fastUpdateInterval;
        this.stopMonitoring();
        setTimeout(() => this.startMonitoring(), 500);
    }

    // Stop monitoring when task completes
    if (data.IsCompleted || data.HasError || data.IsCancelled) {
        this.stopMonitoring();

        if (this.config.onComplete && data.IsCompleted && !data.HasError && !data.IsCancelled) {
            this.config.onComplete(data);
        }
    }

    // Update progress bar
    const percent = data.PercentCompleted || 0;
    this.state.elements.progressBar.style.width = percent + '%';
    this.state.elements.percent.textContent = percent + '%';

    // Update basic info
    this.state.elements.taskId.textContent = data.TaskId || '--';
    this.state.elements.timeStart.textContent = data.TimeStartDisplay || '--';
    this.state.elements.timeEnd.textContent = data.TimeEndDisplay || '--';
    this.state.elements.timeDuration.textContent = data.TimeUsedDisplay || '--';

    // Update status
    if (data.HasError) {
        this.state.elements.status.textContent = 'Error';
        this.state.elements.statusMsg.textContent = data.ErrorMsg || '';
        this.state.elements.statusCell.className = 'status-error';
        if (this.config.onError) {
            this.config.onError(data.ErrorMsg);
        }
    } else if (data.IsCancelled) {
        this.state.elements.status.textContent = 'Cancelled';
        this.state.elements.statusMsg.textContent = '';
        this.state.elements.statusCell.className = 'status-error';
    } else if (data.IsCompleted) {
        this.state.elements.status.textContent = 'Completed';
        this.state.elements.statusMsg.textContent = '';
        this.state.elements.statusCell.className = 'status-complete';
    } else {
        this.state.elements.status.textContent = 'Running';
        this.state.elements.statusMsg.textContent = '';
        this.state.elements.statusCell.className = 'status-running';
    }

    // Update file info
    if (data.FileName && data.FileName.length > 0) {
        this.state.elements.filename.innerHTML =
            `<a href="${data.FileDownloadUrl}" target="_blank">${data.FileName}</a>`;
    } else {
        this.state.elements.filename.textContent = data.FileName || '--';
    }
    this.state.elements.sha256.textContent = data.SHA256 || '--';

    // Update backup-specific info
    if (data.TaskType === 1) {
        this.state.elements.tableName.textContent = data.CurrentTableName || '--';
        this.state.elements.tableIndex.textContent = data.CurrentTableIndex || '--';
        this.state.elements.tableTotal.textContent = data.TotalTables || '--';
        this.state.elements.rowsCurrent.textContent = data.CurrentRowIndex || '--';
        this.state.elements.rowsTotal.textContent = data.TotalRows || '--';
        this.state.elements.tableRowsCurrent.textContent = data.CurrentRowCurrentTable || '--';
        this.state.elements.tableRowsTotal.textContent = data.TotalRowsCurrentTable || '--';

        // Clear restore fields
        this.state.elements.bytesCurrent.textContent = '--';
        this.state.elements.bytesTotal.textContent = '--';
    }

    // Update restore-specific info
    if (data.TaskType === 2) {
        this.state.elements.bytesCurrent.textContent = this.formatBytes(data.CurrentBytes) || '--';
        this.state.elements.bytesTotal.textContent = this.formatBytes(data.TotalBytes) || '--';

        // Clear backup fields
        this.state.elements.tableName.textContent = '--';
        this.state.elements.tableIndex.textContent = '--';
        this.state.elements.tableTotal.textContent = '--';
        this.state.elements.rowsCurrent.textContent = '--';
        this.state.elements.rowsTotal.textContent = '--';
        this.state.elements.tableRowsCurrent.textContent = '--';
        this.state.elements.tableRowsTotal.textContent = '--';
    }

    // Call progress callback
    if (this.config.onProgress) {
        this.config.onProgress(data);
    }
},
```

### resetUI()

```javascript
resetUI() {
    const elementsToReset = [
        'taskId', 'timeStart', 'timeEnd', 'timeDuration',
        'filename', 'sha256', 'tableName', 'tableIndex', 'tableTotal',
        'rowsCurrent', 'rowsTotal', 'tableRowsCurrent', 'tableRowsTotal',
        'bytesCurrent', 'bytesTotal'
    ];

    elementsToReset.forEach(elementKey => {
        if (this.state.elements[elementKey]) {
            this.state.elements[elementKey].textContent = '--';
        }
    });

    // Reset progress bar
    this.state.elements.progressBar.style.width = '0%';
    this.state.elements.percent.textContent = '0%';
    this.state.elements.status.textContent = 'Ready';
    this.state.elements.statusMsg.textContent = '';
    this.state.elements.statusCell.className = '';
},
```

### startMonitoring()

```javascript
startMonitoring() {
   this.stopMonitoring();
   this.state.intervalTimer = setInterval(() => this.fetchStatus(), this.state.intervalMs);
},
```
### stopMonitoring()

```javascript
stopMonitoring() {
    if (this.state.intervalTimer) {
        clearInterval(this.state.intervalTimer);
        this.state.intervalTimer = null;
    }
},
```

### showError(message)

```javascript
showError(message) {
    this.state.elements.status.textContent = 'Error';
    this.state.elements.statusMsg.textContent = message;
    this.state.elements.statusCell.className = 'mbp-status-error';
    console.error('MySqlBackupProgress:', message);
},
```