# `/program`
<table>
  <tr>
    <th rowspan="2">Option</th>
    <th rowspan="2">Arguments</th>
    <th rowspan="2">Action</th>
    <th rowspan="2">Failure reasons</th>
    <th colspan="2">Return value</th>
  </tr>
  <tr>
    <th>On success</th>
    <th>On failure</th>
  </tr>
  <tr>
    <td><code>run</code></td>
    <td><code>&lt;program name&gt; [as &lt;alias&gt;] [&lt;arguments&gt;]</code></td>
    <td>Loads and runs a script.</td>
    <td>The script file does not exist or a script with the same name is already loaded.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>stop</code></td>
    <td><code>&lt;program name&gt;</code></td>
    <td>Stops and unloads a running script.</td>
    <td>No script with the specified name is running.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>reset</code></td>
    <td><code>&lt;program name&gt;</code></td>
    <td>Stops and resets a running script.</td>
    <td>No script with the specified name is running.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>pause</code></td>
    <td><code>&lt;program name&gt;</code></td>
    <td>Pauses a running script.</td>
    <td>No script with the specified name is running.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>get</code></td>
    <td><code>&lt;program name&gt; &lt;variable name&gt;</code></td>
    <td>Displays the value of the specified variable.</td>
    <td>No script with the specified name is running, the variable does not exist or is not public.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>set</code></td>
    <td><code>&lt;program name&gt; &lt;variable name&gt; &lt;value&gt;</code></td>
    <td>Sets the value of the specified variable.</td>
    <td>No script with the specified name is running, the variable does not exist, is not public or is not editable.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>delete</code></td>
    <td><code>&lt;program name&gt; &lt;variable name&gt;</code></td>
    <td>Deletes the specified variable.</td>
    <td>No script with the specified name is running, the variable does not exist, is not public or is not deletable.</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>list</code></td>
    <td><span style="font-style: italic">None</span></td>
    <td>Lists the names of all running scripts.</td>
    <td>No scripts are running.</td>
    <td>Number of running scripts</td>
    <td>0</td>
  </tr>
  <tr>
    <td><code>doc</code></td>
    <td><code>{function|method|property|type} &lt;element name&gt;</code></td>
    <td>Displays the docstring for the given element.</td>
    <td>No element with this name exists.</td>
    <td>1</td>
    <td>0</td>
  </tr>
</table>
