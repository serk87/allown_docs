# Allown

Allown is a collaborative task-management service organized around users, workspaces, projects, and tasks.

## Language

**Registered user**:
A person with a record in Allown's user registry, whether or not they currently belong to a workspace.
_Avoid_: Account, member

**Workspace**:
The top-level collaboration boundary that contains projects and grants membership roles.
_Avoid_: Space, organization

**Service dashboard**:
An operational overview of aggregate counts across the whole Allown service.
_Avoid_: Workspace dashboard, analytics dashboard

**Internal admin console**:
A read-only operator interface for service-wide information that is not part of the end-user application.
_Avoid_: Admin panel, public dashboard


**Cycle**:
A project-bound delivery period with a goal and a planned set of tasks, used to organize sprint or release work and track its progress.
_Avoid_: Sprint, Release, Workspace-wide cycle, milestone

**Cycle baseline**:
The task set recorded when a cycle starts, retained as the reference plan even when its current scope later changes.
_Avoid_: Current task total

**Cycle outcome**:
The result fixed at the moment a cycle is completed, retained as a fact even when its tasks are later changed, removed or moved.
_Avoid_: Current progress, live result

**Cycle manager**:
A person explicitly given the right to plan and close the cycles of a specific project; this is not general project or workspace administration.
_Avoid_: Cycle owner, sprint master

**Cycle transfer**:
An explicit move of a cycle's remaining unfinished tasks into another open cycle of the same project, after which the source cycle is closed separately.
_Avoid_: Rollover, automatic carry-over
