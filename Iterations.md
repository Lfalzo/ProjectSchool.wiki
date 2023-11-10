<h2 id="user-content-versions-management-by-iteration"><a class="heading-link" href="#versions-management-by-iteration">Versions management by iteration<svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></h2>
<table role="table">
<thead>
<tr>
<th>Version</th>
<th>What</th>
<th>How</th>
<th>Much</th>
<th>When</th>
<th>Project</th>
</tr>
</thead>
<tbody>
<tr>
<td>Commit 1</td>
<td>Initial Commit</td>
<td>implement cycle domain with Iterable(Cycle)</td>
<td>TH and API rest</td>
<td>26/10/2023</td>
<td>
<a href="https://github.com/Lfalzo/ProjectSchool/blob/dbee47bfcb95677dccf9124df7ce032282b74c0a/src/main/java/com/example/ProjectSchool/model/Cycle.java">Cycle.java</a>
</td>
</tr>
<tr>
<td>Commit 2</td>
<td>methods, connection database, JPA-H2</td>
<td>create methods, implement repository and JPA, install H2, create service and queries</td>
<td>JPA, H2 just get all cycles</td>
<td>30/10/2023</td>
<td><a href="https://github.com/Lfalzo/ProjectSchool/tree/4a97293bf8cdc90d318134e9f4789c77040ee425/src/main/java/com/example/ProjectSchool">complement class and connection bd</a></td>
</tr>
<tr>
<td>Commit 3</td>
<td>Complete connection to the database and data creation</td>
<td>domain cycles</td>
<td>functional database</td>
<td>07/11/2023</td>
<td><a href="https://github.com/Lfalzo/ProjectSchool/blob/5cef8352cc3753c445726b88d77bb0f8da3e7046/src/main/java/com/example/ProjectSchool/controller/CycleController.java">CycleController.java</a></td>
</tr>
<tr>
<td>Commit 4</td>
<td>CRUD on Thymeleaf complete</td>
<td>domain newCycle, editCycle</td>
<td>Create, Read, Update, Delete</td>
<td>08/11/2023</td>
<td><a href="https://github.com/Lfalzo/ProjectSchool/blob/0bd4aac9b3e75ae687dac62d71c93a31b15dc7a5/src/main/resources/templates/new_cycle.html">NewCycle.html</a>, <a href="https://github.com/Lfalzo/ProjectSchool/blob/0bd4aac9b3e75ae687dac62d71c93a31b15dc7a5/src/main/resources/templates/edit_cycle.html">EditCycle.html</a> </td>
</tr>
<tr>
<td>Commit 5</td>
<td>Read, Delete on API REST</td>
<td>domain cycleRestController</td>
<td>Read, Delete</td>
<td>09/11/2023</td>
<td><a href="https://github.com/Lfalzo/ProjectSchool/blob/bdcd2286e7637f68520ed232c4f010281a918838/src/main/java/com/example/ProjectSchool/RestController/CycleRestController.java">Rest Controller</a></td>
</tr>
</tbody>
</table>