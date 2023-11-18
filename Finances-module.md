## Base concept

### Storing data

Any named category can be made. Each category stores a column of values ((+) if you earn, (-) if you spend money) with a date.

Each category can be a sub-category of one other. This way if a sub-category gets a new value, the parent category will have that too.

### Database

A Git repository functions as a database. In a `Finances` folder, JSON files contain each category.

### Actions

#### Creating a category

Create a category by naming it, optionally selecting a parent category and giving an initial value to it.

#### Earn/Spend money

Select **`Earned`** or **`Spent`**, select a category and type in the value.

### UI

The home page has a simple button to get to the Finances module.

In the module there is a list of categories, each with the sum of the values in it. On top of the list is the **`Create New Category`** button.