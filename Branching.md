# Branches
<table>
  <thead>
    <tr>
      <th>Instance</th>
      <th>Branch</th>
      <th>Description, Instructions, Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Stable</td>
      <td>master</td>
      <td>Accepts merges from Working and Hotfix</td>
    </tr>
    <tr>
      <td>Working</td>
      <td>development</td>
      <td>Always branch off Stable<br/>Accepts merges from Features/Issues/Bugs</td>
    </tr>
    <tr>
      <td>Features/Issues/Bugs</td>
      <td>fe_* / is_* / bug_* </td>
      <td>Always branch off HEAD of Working</td>
    </tr>
    <tr>
      <td>Hotfix</td>
      <td>hf_*</td>
      <td>Always branch off Stable</td>
    </tr>
  </tbody>
</table>

# Main Branches

The main repository will always hold two evergreen branches:

* `master`
* `development`

The main branch should be considered `origin/master` and will be the main branch where the source code of `HEAD` always reflects a state with the latest delivered development changes for the next release. As a developer, you will be branching and merging from `development`.

Consider `origin/master` to always represent the latest code deployed to production. During day to day development, the `master` branch will not be interacted with.

When the source code in the `development` branch is stable and has been deployed, all of the changes will be merged into `master` and tagged with a release number. *How this is done in detail will be discussed later.*

## Supporting Branches

Supporting branches are used to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited lifetime, since they will be removed eventually.

The different types of branches we may use are:

* Feature branches
* Bug branches
* Hotfix branches

Each of these branches has a specific purpose and is bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. Each branch and its usage is explained below.


### Feature Branches

Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the `development` branch.

During the lifespan of the feature development, the lead should watch the `development` branch (network tool or branch tool in GitHub) to see if there have been commits since the feature was branched. Any and all changes to `development` should be merged into the feature before merging back to `development`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

`<tbd number>` represents the project to which Project Management will be tracked.
`<developer>` represents the initials of the responsible dev. E.g.: Tom George Smith -> tgs

* Must branch from: `development`
* Must merge back into: `development`
* Branch naming convention: `fe_<tbd_number>_<developer>`

#### Working with a feature branch

If the branch does not exist yet (check with the Lead), create the branch locally and then push to GitHub. A feature branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b fe_id_dev origin/development                 // creates a local branch for the new feature
$ git push origin fe_id_dev                                    // makes the new feature remotely available
```

Periodically, changes made to `development` (if any) should be merged back into your feature branch.

```
$ git merge origin/development                                 // merges changes from master into the feature branch
```

When development on the feature is complete, the developer in charge should merge changes into `development` and then make sure the remote branch is deleted.

```
$ git checkout development                               // change to the master branch  
$ git merge --no-ff fe_id_dev                            // makes sure to create a commit object during merge
$ git push origin development                            // push merge changes
$ git push origin :fe_id_dev                             // deletes the remote branch
```

### Bug Branches

Bug branches differ from feature branches only semantically. Bug branches will be created when there is a bug on the live site that should be fixed and merged into the next deployment. For that reason, a bug branch typically will not last longer than one deployment cycle. Additionally, bug branches are used to explicitly track the difference between bug development and feature development. No matter when the bug branch will be finished, it will always be merged back into `development`.

Although likelihood will be less, during the lifespan of the bug development, the lead should watch the `development` branch (network tool or branch tool in GitHub) to see if there have been commits since the bug was branched. Any and all changes to `development` should be merged into the bug before merging back to `master`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

`<tbd number>` represents the Basecamp project to which Project Management will be tracked. 
`<developer>` represents the initials of the responsible dev. E.g.: Tom George Smith -> tgs

* Must branch from: `development`
* Must merge back into: `development`
* Branch naming convention: `bug_<tbd number>_<developer>`

#### Working with a bug branch

If the branch does not exist yet, create the branch locally and then push to GitHub. A bug branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b bug_id_dev origin/development                     // creates a local branch for the new bug
$ git push origin bug_id_dev                                        // makes the new bug remotely available
```

Periodically, changes made to `development` (if any) should be merged back into your bug branch.

```
$ git merge origin/development                                      // merges changes from master into bug branch
```

When development on the bug is complete, the developer in charge should merge changes into `development` and then make sure the remote branch is deleted.

```
$ git checkout development                               // change to the master branch  
$ git merge --no-ff bug_id_dev                           // makes sure to create a commit object during merge
$ git push origin development                            // push merge changes
$ git push origin :bug_id_dev                            // deletes the remote branch
```

### Hotfix Branches

A hotfix branch comes from the need to act immediately upon an undesired state of a live production version. Additionally, because of the urgency, a hotfix is not required to be pushed during a scheduled deployment. Due to these requirements, a hotfix branch is always branched from a tagged `stable` branch. This is done for two reasons:

* Development on the `development` branch can continue while the hotfix is being addressed.
* A tagged `stable` branch still represents what is in production. At the point in time where a hotfix is needed, there could have been multiple commits to `development` which would then no longer represent production.

`<tbd number>` represents the Basecamp project to which Project Management will be tracked. 
`<developer>` represents the initials of the responsible dev. E.g.: Tom George Smith -> tgs

* Must branch from: tagged `stable`
* Must merge back into: `development` and `master`
* Branch naming convention: `hf_<tbd number>_<developer>`

#### Working with a hotfix branch

If the branch does not exist yet, create the branch locally and then push to GitHub. A hotfix branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b hf_id_dev stable                  // creates a local branch for the new hotfix
$ git push origin hf_id_dev                         // makes the new hotfix remotely available
```

When development on the hotfix is complete, the dev in charge should merge changes into `master` and then update the tag.

```
$ git checkout master                               // change to the stable branch
$ git merge --no-ff hf_id_dev                       // forces creation of commit object during merge
$ git tag -a <tag>                                  // tags the fix
$ git push origin master --tags                     // push tag changes
```

Merge changes into `development` so not to lose the hotfix and then delete the remote hotfix branch.

```
$ git checkout development                               // change to the master branch
$ git merge --no-ff hf_id_dev                            // forces creation of commit object during merge
$ git push origin development                            // push merge changes
$ git push origin :hf_id_dev                             // deletes the remote branch
```

## Workflow Diagram

![Git Branching Model](http://f.cl.ly/items/3i1Z3n1T1k392r1A3Q0m/gitflow-model.001.png)  