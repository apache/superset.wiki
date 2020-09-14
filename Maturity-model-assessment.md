Mentors and community members are encouraged to contribute to this page and comment on it, the following table summarizes the project's self-assessment against the Apache Maturity Model.


<table>
  <tr>
   <td><strong>ID</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Status</strong>
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Code</em></strong>
   </td>
  </tr>
  <tr>
   <td>CD10
   </td>
   <td>The project produces Open Source software, for distribution to the public at no charge.
   </td>
   <td><strong>YES.</strong> Everything is hosted at the Apache Software Foundation Github
   </td>
  </tr>
  <tr>
   <td>CD20
   </td>
   <td>The project's code is easily discoverable and publicly accessible.
   </td>
   <td><strong>YES.</strong> Everything is hosted at the Apache Software Foundation
   </td>
  </tr>
  <tr>
   <td>CD30
   </td>
   <td>The code can be built in a reproducible way using widely available standard tools.
   </td>
   <td><strong>YES.</strong> 
   </td>
  </tr>
  <tr>
   <td>CD40
   </td>
   <td>The full history of the project's code is available via a source code control system, in a way that allows any released version to be recreated.
   </td>
   <td><strong>YES.</strong> Everything is in the ASF Git repository.
   </td>
  </tr>
  <tr>
   <td>CD50
   </td>
   <td>The provenance of each line of code is established via the source code control system, in a reliable way based on strong authentication of the committer. When third-party contributions are committed, commit messages provide reliable information about the code provenance.
   </td>
   <td><strong>YES. </strong>Superset tracks code change using Github, all PRs required reviews by committers before changes are merged. 
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Licenses and Copyright</em></strong>
   </td>
  </tr>
  <tr>
   <td>LC10
   </td>
   <td>The code is released under the Apache License, version 2.0.
   </td>
   <td><strong>YES</strong>. <a href="https://github.com/apache/incubator-superset/blob/master/LICENSE.txt">See license </a>
   </td>
  </tr>
  <tr>
   <td>LC20
   </td>
   <td>Libraries that are mandatory dependencies of the project's code do not create more restrictions than the Apache License does.[3], [4]
   </td>
   <td><strong>YES</strong>. See below 
<p>
<a href="https://superset.apache.org/installation.html#os-dependencies">OS dependencies</a>, <a href="https://superset.apache.org/installation.html#database-dependencies">database dependencies</a>
   </td>
  </tr>
  <tr>
   <td>LC30
   </td>
   <td>The libraries mentioned in LC20 are available as Open Source software.
   </td>
   <td><strong>YES</strong>. See below 
<p>
<a href="https://superset.apache.org/installation.html#os-dependencies">OS dependencies</a>, <a href="https://superset.apache.org/installation.html#database-dependencies">database dependencies</a>
   </td>
  </tr>
  <tr>
   <td>LC40
   </td>
   <td>Committers are bound by an Individual Contributor Agreement (the "Apache iCLA") that defines which code they are allowed to commit and how they need to identify code that is not their own.
   </td>
   <td><strong>YES</strong>. All committers have registered iCLAs
   </td>
  </tr>
  <tr>
   <td>LC50
   </td>
   <td>The copyright ownership of everything that the project produces is clearly defined and documented.
   </td>
   <td>YES. <a href="https://whimsy.apache.org/pods/project/superset">see details</a>
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Releases</em></strong>
   </td>
  </tr>
  <tr>
   <td>RE10
   </td>
   <td>Releases consist of source code, distributed using standard and open archive formats that are expected to stay readable in the long term.
   </td>
   <td><strong>YES</strong>. 7 releases have been produced so far and have been reviewed by IPMCs within Apache structure
   </td>
  </tr>
  <tr>
   <td>RE20
   </td>
   <td>Releases are approved by the project's PMC (see CS10), in order to make them an act of the Foundation.
   </td>
   <td><strong>YES</strong>.  All incubating releases have been approved by the community and the Incubator.
   </td>
  </tr>
  <tr>
   <td>RE30
   </td>
   <td>Releases are signed and/or distributed along with digests that can be reliably used to validate the downloaded archives.
   </td>
   <td><strong>YES</strong>. see the releases <a href="https://github.com/apache/incubator-superset/wiki#releases">here </a>
   </td>
  </tr>
  <tr>
   <td>RE40
   </td>
   <td>Convenience binaries can be distributed alongside source code but they are not Apache Releases -- they are just a convenience provided with no guarantee.
   </td>
   <td><strong>YES</strong>. see the releases <a href="https://pypi.org/project/apache-superset/">here </a>
   </td>
  </tr>
  <tr>
   <td>RE50
   </td>
   <td>The release process is documented and repeatable to the extent that someone new to the project is able to independently generate the complete set of artifacts required for a release.
   </td>
   <td><strong>YES</strong>.  The release process is documented <a href="https://github.com/apache/incubator-superset/tree/master/RELEASING">here</a>
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Quality</em></strong>
   </td>
  </tr>
  <tr>
   <td>QU10
   </td>
   <td>The project is open and honest about the quality of its code. Various levels of quality and maturity for various modules are natural and acceptable as long as they are clearly communicated.
   </td>
   <td><strong>YES</strong>. The project records all bugs in the GitHub <a href="https://github.com/apache/incubator-superset/issues">issues</a>. 
   </td>
  </tr>
  <tr>
   <td>QU20
   </td>
   <td>The project puts a very high priority on producing secure software.[7]
   </td>
   <td><strong>YES</strong>. Security issues are treated with the highest priority.
   </td>
  </tr>
  <tr>
   <td>QU30
   </td>
   <td>The project provides a well-documented channel to report security issues, along with a documented way of responding to them.
   </td>
   <td><strong>YES</strong>. The website provides a link to the ASF security information.
   </td>
  </tr>
  <tr>
   <td>QU40
   </td>
   <td>The project puts a high priority on backwards compatibility and aims to document any incompatible changes and provide tools and documentation to help users transition to new features.
   </td>
   <td><strong>YES</strong>. This <a href="https://github.com/apache/incubator-superset/tree/master">file</a> includes all backward compatibility issues between different versions of Superset.
   </td>
  </tr>
  <tr>
   <td>QU50
   </td>
   <td>The project strives to respond to documented bug reports in a timely manner.
   </td>
   <td><strong>YES</strong>. The project uses <a href="https://github.com/apache/incubator-superset/issues">github issues</a> to handle bugs as well as any other types of issues reported on it. A focus is put on making sure that issues are responded to swiftly.
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Community</em></strong>
   </td>
  </tr>
  <tr>
   <td>CO10
   </td>
   <td>The project has a well-known homepage that points to all the information required to operate according to this maturity model.
   </td>
   <td>Our website contains information including technical details, installation, community contribution, security information, contribution guide that is required by ASF. All items on the apache poddling website checklist are checked. 
<p>
<a href="http://superset.apache.org">superset.apache.org</a>
   </td>
  </tr>
  <tr>
   <td>CO20
   </td>
   <td>The community welcomes contributions from anyone who acts in good faith and in a respectful manner and adds value to the project.
   </td>
   <td><strong>YES</strong>. The community welcomes all forms of contribution. <a href="https://github.com/apache/incubator-superset/blob/master/CONTRIBUTING.md">Contribution guide</a> is documented in github. 
   </td>
  </tr>
  <tr>
   <td>CO30
   </td>
   <td>Contributions include not only source code, but also documentation, constructive bug reports, constructive discussions, marketing and generally anything that adds value to the project.
   </td>
   <td><strong>YES</strong>. Please see the contribution guide <a href="https://github.com/apache/incubator-superset/blob/master/CONTRIBUTING.md">page</a>. The contribution guide page includes orientation, pull request guidelines and different types of contributions.
   </td>
  </tr>
  <tr>
   <td>CO40
   </td>
   <td>The community is meritocratic and over time aims to give more rights and responsibilities to contributors who add value to the project.
   </td>
   <td><strong>YES</strong>. The community has elected 33 new committers and 21 PPMC members during incubation.
   </td>
  </tr>
  <tr>
   <td>CO50
   </td>
   <td>The way in which contributors can be granted more rights such as commit access or decision power is clearly documented and is the same for all contributors.
   </td>
   <td><strong>YES</strong>. The criteria is documented in the <a href="https://github.com/apache/incubator-superset/blob/master/CONTRIBUTING.md">contribution guide</a>.
   </td>
  </tr>
  <tr>
   <td>CO60
   </td>
   <td>The community operates based on consensus of its members (see CS10) who have decision power. Dictators, benevolent or not, are not welcome in Apache projects.
   </td>
   <td><strong>YES</strong>. The project works to build consensus. All votes have been unanimous so far.
   </td>
  </tr>
  <tr>
   <td>CO70
   </td>
   <td>The project strives to answer user questions in a timely manner.
   </td>
   <td><strong>YES</strong>. The project typically provides detailed answers to user questions within a few hours via mailing list.
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Consensus Building</em></strong>
   </td>
  </tr>
  <tr>
   <td>CS10
   </td>
   <td>The project maintains a public list of its contributors who have decision power -- the project's PMC (Project Management Committee) consists of those contributors.
   </td>
   <td><strong>YES</strong>. The project has a team page that lists all the contributors along with their associated roles.
   </td>
  </tr>
  <tr>
   <td>CS20
   </td>
   <td>Decisions are made by consensus among PMC members and are documented on the project's main communications channel. Community opinions are taken into account but the PMC has the final word if needed.
   </td>
   <td><strong>YES</strong>. All decisions, including adding new PPMC and committers, have been made via mailing list. 
   </td>
  </tr>
  <tr>
   <td>CS30
   </td>
   <td>Documented voting rules are used to build consensus when discussion is not sufficient.
   </td>
   <td><strong>YES</strong>. The project uses the standard ASF voting rules. Voting rules are clearly stated before the voting starts for each individual vote.
   </td>
  </tr>
  <tr>
   <td>CS40
   </td>
   <td>In Apache projects, vetoes are only valid for code commits and are justified by a technical explanation, as per the Apache voting rules defined in CS30.
   </td>
   <td><strong>YES</strong>. The project hasn’t used a veto at any point and relies on robust code reviews.
   </td>
  </tr>
  <tr>
   <td>CS50
   </td>
   <td>All "important" discussions happen asynchronously in written form on the project's main communications channel. Offline, face-to-face or private discussions that affect the project are also documented on that channel.
   </td>
   <td><strong>YES</strong>. The project has been making important decisions on the project mailing lists. Minor decisions may occasionally happen during code reviews, which are also asynchronous and in written form.
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong><em>Independence</em></strong>
   </td>
  </tr>
  <tr>
   <td>IN10
   </td>
   <td>The project is independent from any corporate or organizational influence.
   </td>
   <td><strong>YES</strong>. Superset originated from a donation by Airbnb, however it has strived to add external contributors and has now PPMC members that are mainly from 4 different companies (Preset, Airbnb, Lyft, Dropbox) and contributors from worldwide. 
   </td>
  </tr>
  <tr>
   <td>IN20
   </td>
   <td>Contributors act as themselves as opposed to representatives of a corporation or organization.
   </td>
   <td><strong>YES</strong>. All Superset committers and contributors act on their own initiative without representing any corporation. 
   </td>
  </tr>
</table>