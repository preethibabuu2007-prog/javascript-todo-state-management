# Project Report — JavaScript Logic & State Management

## Objective
Build a state-driven To-Do List to demonstrate DOM manipulation, event handling, CRUD operations and browser persistence.

## CRUD
**Create:** form submission adds a task object.  
**Read:** `render()` creates task elements from the state array.  
**Update:** checkbox changes completion state and Edit/Save changes titles.  
**Delete:** Delete removes the selected task.

## Persistence
Tasks are serialized with `JSON.stringify()` and stored with `localStorage.setItem()`. They are restored with `localStorage.getItem()` when the page loads.

## Filtering
All, Active and Completed filters derive visible tasks from the same application state.

## Event Delegation
One delegated click listener on the task list handles Edit, Save and Delete actions for dynamically created elements. A delegated change listener handles checkboxes.

## Learning Outcomes
DOM manipulation, event delegation, CRUD, arrays/objects, JSON, localStorage, state-driven rendering and responsive UI development.
