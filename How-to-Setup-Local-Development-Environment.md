<div id="maincol">
	<div id="wikipage">
		<div id="wikimaincol" class="vt">
			<h2><a name="Get_Eclipse"></a>Get Eclipse<a class="section_anchor" href="#Get_Eclipse"></a></h2>
			<ol>
				<li>Get eclipse 3.7, "Eclipse IDE for Java EE Developers, 210 MB" here: <a rel="nofollow" href="http://www.eclipse.org/downloads/">http://www.eclipse.org/downloads/</a></li>
				<li>You might want to increase max heap size available to Eclipse: <a rel="nofollow" href="http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse%3F">http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse%3F</a></li>
			</ol>
			<h2><a name="Install_plugin_for_Eclipse"></a>Install M2Eclipse plugin for Eclipse<a class="section_anchor" href="#Install_plugin_for_Eclipse"></a></h2>
			<ol>
				<li>Add m2eclipse repository. In eclipse: Help-&gt;Install New Software. </li>
				<li>In "Work with:" textbox, type <a rel="nofollow" href="http://m2eclipse.sonatype.org/sites/m2e">http://m2eclipse.sonatype.org/sites/m2e</a> and hit "add..." </li>
				<li>In the popup, type "M2Eclipse", keep the location as <a rel="nofollow" href="http://m2eclipse.sonatype.org/sites/m2e">http://m2eclipse.sonatype.org/sites/m2e</a>, hit OK </li>
				<li>Wait for the "Maven Integration for Eclipse" option to display. Then select it and hit Next, next, finish. You'll need to accept the license. </li>
				<li>Restart Eclipse when prompted. </li>
			</ol>
			<h2><a name="Install_EGit_plugin_for_Eclipse"></a>Install EGit plugin for Eclipse<a class="section_anchor" href="#Install_EGit_plugin_for_Eclipse"></a></h2>
			<ol>
				<li>Add m2eclipse repository. In eclipse: Help-&gt;Install New Software. </li>
				<li>In "Work with:" textbox, type <a rel="nofollow" href="http://eclipse.org/egit/download/">http://eclipse.org/egit/download/</a> and hit "add..." </li>
				<li>In the popup, type "EGit", keep the location as <a rel="nofollow" href="http://eclipse.org/egit/download/">http://eclipse.org/egit/download/</a>, hit OK </li>
				<li>Wait for the "EGit" option to display. Then select it and hit Next, next, finish. You'll need to accept the license. </li>
				<li>Restart Eclipse when prompted. </li>
			</ol>
			<h2><a name="Get_Tomcat_7"></a>Get Tomcat 7<a class="section_anchor" href="#Get_Tomcat_7"></a></h2>
			<ol>
				<li>Download Core (.zip or .tar.gz) from here: <a rel="nofollow" href="http://tomcat.apache.org/download-70.cgi">http://tomcat.apache.org/download-70.cgi</a></li>
				<li>Unzip/Untar it </li>
			</ol>
			<h2><a name="Add_Tomcat_7_Server_to_Eclipse"></a>Add Tomcat 7 Server to Eclipse<a class="section_anchor" href="#Add_Tomcat_7_Server_to_Eclipse"></a></h2>
			<ol>
				<li>In Eclipse, open the "Servers" tab (should be near the bottom). </li>
				<li>Right click in the blank space within the tab pane and click on "New"-&gt;"Server..." </li>
				<li>Open the "Apache" folder, and select "Tomcat v7.0 Server". Click Next. </li>
				<li>Specify the Tomcat installation directory. This is the root folder of the unzipped/untar'ed tomcat folder from above. Click Finish. Now the Tomcat server should show up in the Servers tab in Eclipse. </li>
				<li>Double click on the Tomcat server in the Servers tab. This will bring up the server settings. </li>
				<li>For "Server Locations", select "Use Tomcat installation (takes control of Tomcat installation). </li>
				<li>For "Deploy path:", you should see "wtpwebapps". Change this to "webapps". </li>
				<li>Save the file. </li>
				<li>Now edit the context.xml file to allow vlewrapper-to-webapp-to-curriculum cross-context communication. In the Project Explorer tab, you should see a folder called "Servers". Expand it, expand "Tomcat v7.0 Server at localhost-config" folder, and edit the context.xml file inside it. </li>
				<pre class="prettyprint">
					<span class="com"># add crossContext="true"</span><span class="pln"><br>
					</span><span class="pun">&lt;</span><span class="typ">Context</span><span class="pln"> crossContext</span><span class="pun">=</span><span class="str">"true"</span><span class="pun">&gt;</span><span class="pln"> &nbsp; </span>
				</pre>
				<li>You might want to understand the advantages/disadvantages of using your Tomcat installation on Eclipse: <a rel="nofollow" href="http://wiki.eclipse.org/WTP_Tomcat_FAQ#What_are_the_advantages_and_disadvantages_of_using_the_server_instance_from_my_Tomcat_installation.3F">http://wiki.eclipse.org/WTP_Tomcat_FAQ#What_are_the_advantages_and_disadvantages_of_using_the_server_instance_from_my_Tomcat_installation.3F</a></li>
			</ol>
			<h2><a name="Checkout_source_files"></a>Checkout source files<a class="section_anchor" href="#Checkout_source_files"></a></h2>
			<ol>
				<li>In Eclipse, go to Window-&gt;Show Perspective-&gt;Other..., and select "Git Repository Exploring". </li>
				<li>In the "Git Repositories" tab, click on the icon to "Clone a Git Repository and add a clone to this view". This will popup a window titled "Clone Git Repository". </li>
				<li>In the popup, fill in <a rel="nofollow" href="https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-VLE.git">https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-VLE.git</a> for URI. The rest of the form should be filled out automatically. You may want to save the password also. </li>
				<li>Click Next until the end, and click Finish. You can enable Gerrit Code Review if prompted in any of the pages. When this is done, you should see wise4.vlewrapper repository in the Git Repositories tab. </li>
				<li>Right click on wise4.vlewrapper, and click on "Import Projects"...Click on "Import Existing Projects", and Click Finish. This will import the project to your Eclipse workspace and start the build of the project. </li>
				<li>Repeat the steps above for the WISE-Portal project. The url to use is <a rel="nofollow" href="https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-Portal.git">https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-Portal.git</a></li>
			</ol>
			<h2><a name="Add_projects_to_server"></a>Add projects to server<a class="section_anchor" href="#Add_projects_to_server"></a></h2>
			<ol>
				<li>In eclipse's Server tab, right click on the "Tomcat 7.0" and click on "Add and Remove...". Add the projects. Click Finish. </li>
			</ol>
			<h2><a name="Increase_heap_size_for_Tomcat"></a>Increase heap size for Tomcat<a class="section_anchor" href="#Increase_heap_size_for_Tomcat"></a></h2>
			<ol>
				<li>In Eclipse's Run Configurations Window (Run-&gt;Run Configurations...), specify a larger heap size limit for Tomcat in the VM arguments section, for example, by adding </li>
				<pre class="prettyprint">
					<span class="pun">-</span><span class="typ">Xms256m</span><span class="pln"></span><span class="pun">-</span><span class="typ">Xmx512m</span><span class="pln"></span><span class="pun">-</span><span class="pln">XX</span><span class="pun">:</span><span class="typ">PermSize</span><span class="pun">=</span><span class="lit">256m</span><span class="pln"></span><span class="pun">-</span><span class="pln">XX</span><span class="pun">:</span><span class="typ">MaxPermSize</span><span class="pun">=</span><span class="lit">512m</span>
				</pre>
			</ol>
			<h2><a name="Start_the_server"></a>Start the server<a class="section_anchor" href="#Start_the_server"></a></h2>
			<ol>
				<li>In Eclipse's Server tab, click on the Green "Play" icon, or right click on the "Tomcat 7.0" and click Start. </li>
			</ol>
			<h2><a name="Check_that_it_works"></a>Check that it works<a class="section_anchor" href="#Check_that_it_works"></a></h2>
			<ol>
				<li>Open your browser and go to <a rel="nofollow" href="http://localhost:8080/vlewrapper/view.html">http://localhost:8080/vlewrapper/view.html</a></li>
			</ol>
			<p>
				<strong> ignore the following for now </strong>
			</p>
			<h2><a name="Get_Maven_3+"></a>Get Maven 3+<a class="section_anchor" href="#Get_Maven_3+"></a></h2>
			<ol>
				<li>Go here and download Maven 3+. Unzip it and add it to your system path. </li>
				<li>Unset M2_HOME environment variable, if you have it set. This conflicts with maven3 </li>
			</ol>
			<p>
				Make vlewrapper into an eclipse p run mvn -Dwtpversion=2.0 compile eclipse:eclipse
			</p>
			<p>
				"import existing project into workspace"
			</p>
		</div>
	</div>
</div>
</div>