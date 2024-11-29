## Frontend Test Reports

### Vitest UI Report
Ran on commit `f31a032`
```
 ✓ src/App.test.tsx (1)
   ✓ welcome test is shown
 ✓ src/components/Answers.test.tsx (4)
   ✓ Answers (4)
     ✓ renders answers correctly
     ✓ does not show vote buttons for unauthorized users
     ✓ shows vote buttons for authorized users
     ✓ calls upvoteAnswer when authorized user votes
 ✓ src/components/CreateAnswerForm.test.tsx (7)
   ✓ CreateAnswerForm (7)
     ✓ renders form elements correctly
     ✓ toggles between write and preview modes
     ✓ preview/write buttons do not submit the form
     ✓ submits form with content when Post Answer is clicked
     ✓ disables submit button when content is empty
     ✓ shows loading state while submitting
     ✓ clears textarea after successful submission
 ✓ src/components/CreateTagForm.test.tsx (6)
   ✓ CreateTagForm (6)
     ✓ renders form elements correctly
     ✓ submits form with valid data when 'Create Tag' is clicked
     ✓ disables submit button when form is empty
     ✓ shows loading state while creating the tag
     ✓ clears form inputs after successful submission
     ✓ does not submit if fields are empty
 ✓ src/components/CreateTagPage.test.tsx (6)
   ✓ CreateTagPage (6)
     ✓ renders CreateTagForm correctly
     ✓ submits the form with valid data
     ✓ disables the submit button when fields are empty
     ✓ enables the submit button when fields are filled
     ✓ displays loading state while submitting
     ✓ clears the input fields after successful submission
 ✓ src/components/FilterCheckbox.test.tsx (2)
   ✓ label renders text with label
   ✓ clicking on the label triggers onChange
 ✓ src/components/SearchBar.test.tsx (5) 332ms
   ✓ SearchBar (5) 331ms
     ✓ shows tooltip on first load and hides after 3 seconds
     ✓ shows tooltip on focus after first load
     ✓ focuses search input when '/' is pressed
     ✓ focuses search input when Cmd+K is pressed
     ✓ doesn't trigger shortcuts when typing in input
 ✓ src/routes/home.test.tsx (2)
   ✓ should have no accessibility violations
   ✓ home route renders
 ✓ src/routes/login.test.tsx (3)
   ✓ should have no accessibility violations
   ✓ login calls service
   ✓ log in button goes to /login
 ✓ src/routes/profile.test.tsx (5) 429ms
   ✓ Profile component (5) 428ms
     ✓ should have no accessibility violations
     ✓ renders loading state
     ✓ displays user data correctly
     ✓ allows editing and updating profile
     ✓ shows error message on profile fetch error
 ✓ src/routes/question.test.tsx (4) 482ms
   ✓ QuestionPage (4) 481ms
     ✓ should have no accessibility violations 402ms
     ✓ renders question details correctly
     ✓ does not render delete button for non-author
     ✓ renders delete button for author
 ✓ src/routes/search.test.tsx (5)
   ✓ Search component (5)
     ✓ should have no accessibility violations
     ✓ renders loading state
     ✓ renders tags correctly
     ✓ renders no results message
     ✓ renders error state
 ✓ src/routes/signup.test.tsx (4) 792ms
   ✓ should have no accessibility violations 422ms
   ✓ signup calls service
   ✓ signup with invalid email shows validation error
   ✓ signup with invalid password shows validation error
 ✓ src/routes/tag.test.tsx (2)
   ✓ TagPage (2)
     ✓ renders tag details correctly
     ✓ does not render 'Follow' button for unauthenticated users
 ✓ src/components/ui/tabs.test.tsx (3)
   ✓ Tabs Accessibility (3)
     ✓ should have no accessibility violations
     ✓ should be keyboard navigable
     ✓ should have proper ARIA attributes

 Test Files  15 passed (15)
      Tests  59 passed (59)
   Start at  20:44:41
   Duration  3.81s (transform 995ms, setup 5.95s, collect 10.22s, tests 3.64s, environment 4.74s, prepare 947ms)
```
### Coverage Report from v8
The following is the coverage report from v8 for the frontend.
 ```
 % Coverage report from v8
--------------------------------|---------|----------|---------|---------|----------------------------------------------------------------
File                            | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
--------------------------------|---------|----------|---------|---------|----------------------------------------------------------------
All files                       |   58.46 |    65.77 |   29.38 |   58.46 |
 frontend                       |       0 |        0 |       0 |       0 |
  openapi-codegen.config.ts     |       0 |        0 |       0 |       0 | 1-24
  postcss.config.js             |       0 |        0 |       0 |       0 | 1-6
  tailwind.config.cjs           |       0 |        0 |       0 |       0 | 1-79
 frontend/src                   |       0 |        0 |       0 |       0 |
  App.tsx                       |       0 |        0 |       0 |       0 | 1-23
  main.tsx                      |       0 |        0 |       0 |       0 | 1-8
 frontend/src/components        |      50 |    76.47 |   60.86 |      50 |
  AnswerCard.tsx                |    5.55 |      100 |       0 |    5.55 | 20-67
  AnswerItem.tsx                |     100 |       50 |     100 |     100 | 73
  Answers.tsx                   |   87.23 |       50 |      75 |   87.23 | 42-43,55-58
  CodeSnippet.tsx               |   19.04 |      100 |       0 |   19.04 | 27-96
  ContentWithSnippets.tsx       |   52.27 |     62.5 |     100 |   52.27 | 19-38,50-53
  CreateAnswerForm.tsx          |   96.22 |    86.66 |     100 |   96.22 | 39-40
  CreateTagForm.tsx             |     100 |      100 |     100 |     100 |
  CreateTagPage.tsx             |   69.23 |      100 |      50 |   69.23 | 12-15
  ErrorAlert.tsx                |     100 |      100 |     100 |     100 |
  ErrorBoundary.tsx             |   35.89 |    66.66 |      50 |   35.89 | 20-21,24-25,29-72
  ExerciseCard.tsx              |    6.06 |      100 |       0 |    6.06 | 16-60
  FilterCheckbox.tsx            |   96.87 |       25 |     100 |   96.87 | 19
  FollowButton.tsx              |    3.07 |      100 |       0 |    3.07 | 10-83
  FullscreenLoading.tsx         |   95.45 |      100 |     100 |   95.45 | 14
  HighlightedQuestionCard.tsx   |    5.55 |      100 |       0 |    5.55 | 9-56
  HighlightedQuestionsBox.tsx   |   17.64 |      100 |       0 |   17.64 | 8-28
  InfiniteScroll.tsx            |   76.27 |    66.66 |      50 |   76.27 | 31-35,47-50,67-71,74
  NavbarLayout.tsx              |   96.15 |       75 |   66.66 |   96.15 | 101-103,132
  Profile.tsx                   |       0 |        0 |       0 |       0 | 1-23
  QuestionCard.tsx              |    5.55 |      100 |       0 |    5.55 | 21-68
  SearchBar.tsx                 |   89.02 |    90.47 |   66.66 |   89.02 | 54-56,78-83
  Tag.tsx                       |       0 |        0 |       0 |       0 | 1-57
  TagCard.tsx                   |     100 |      100 |     100 |     100 |
  Tags.tsx                      |    6.66 |      100 |       0 |    6.66 | 14-100
  multi-select.tsx              |   12.86 |      100 |     100 |   12.86 | 66-269
 frontend/src/components/ui     |   75.78 |    81.48 |   18.75 |   75.78 |
  accordion.tsx                 |       0 |        0 |       0 |       0 | 1-54
  alert.tsx                     |     100 |      100 |     100 |     100 |
  aspect-ratio.tsx              |       0 |        0 |       0 |       0 | 1-3
  avatar.tsx                    |     100 |      100 |     100 |     100 |
  badge.tsx                     |     100 |      100 |     100 |     100 |
  button.tsx                    |     100 |      100 |     100 |     100 |
  card.tsx                      |     100 |      100 |     100 |     100 |
  command.tsx                   |   79.74 |      100 |       0 |   79.74 | 25-34,126-138
  dialog.tsx                    |     100 |      100 |     100 |     100 |
  dropdown-menu.tsx             |   92.45 |      100 |       0 |   92.45 | 170-179
  form.tsx                      |   97.93 |    93.33 |     100 |   97.93 | 50-51
  input.tsx                     |     100 |      100 |     100 |     100 |
  label.tsx                     |     100 |      100 |     100 |     100 |
  popover.tsx                   |     100 |      100 |     100 |     100 |
  select.tsx                    |     100 |      100 |     100 |     100 |
  separator.tsx                 |     100 |      100 |     100 |     100 |
  sheet.tsx                     |     100 |      100 |     100 |     100 |
  tabs.tsx                      |     100 |      100 |     100 |     100 |
  textarea.tsx                  |     100 |      100 |     100 |     100 |
  toast.tsx                     |       0 |        0 |       0 |       0 | 1-111
  toaster.tsx                   |       0 |        0 |       0 |       0 | 1-33
  tooltip.tsx                   |     100 |      100 |     100 |     100 |
  use-toast.ts                  |   12.59 |      100 |       0 |   12.59 | 26-29,58-71,74-126,132-188
 frontend/src/lib               |     100 |      100 |     100 |     100 |
  utils.ts                      |     100 |      100 |     100 |     100 |
 frontend/src/routes            |   81.91 |    51.51 |   46.42 |   81.91 |
  create-question.tsx           |   13.11 |      100 |       0 |   13.11 | 43-195
  feed.tsx                      |   83.33 |       10 |     100 |   83.33 | 63-70,87-90,111-114,149-152
  home.tsx                      |     100 |      100 |     100 |     100 |
  index.tsx                     |      95 |      100 |       0 |      95 | 32-34
  login.tsx                     |   97.67 |       80 |     100 |   97.67 | 76-77
  profile.tsx                   |   92.51 |     60.6 |      60 |   92.51 | 35-36,51-55,57-58,62-63
  question.tsx                  |    75.6 |    27.27 |      10 |    75.6 | ...,62-63,65-68,86-87,89-90,95-103,115-122,130,181-183,194-196
  search.tsx                    |   96.55 |    86.66 |      50 |   96.55 | 51-52
  signup.tsx                    |   98.33 |     87.5 |     100 |   98.33 | 105-107
  tag.tsx                       |   92.71 |    16.66 |     100 |   92.71 | 65-66,69-70,73-81
 frontend/src/services          |   81.54 |       80 |      30 |   81.54 |
  auth.tsx                      |   84.84 |       80 |      75 |   84.84 | 26-28,50-51
  exercism.ts                   |   14.28 |      100 |       0 |   14.28 | 39-56,59-78,81-86
  query-client.ts               |   35.71 |      100 |       0 |   35.71 | 8-37
  temporaryMocks.ts             |   95.87 |      100 |       0 |   95.87 | 3-11,13-17
 frontend/src/services/api      |   18.61 |    69.56 |    9.63 |   18.61 |
  programmingForumComponents.ts |   13.36 |      100 |     1.4 |   13.36 | ...1982,2031-2041,2059,2112-2122,2125-2144,2177-2187,2190-2209
  programmingForumContext.ts    |   91.22 |    82.35 |     100 |   91.22 | 50-52,73-74
  programmingForumFetcher.ts    |   14.76 |    33.33 |      25 |   14.76 | 47-170,173-185,202-203,208-217
  programmingForumResponses.ts  |       0 |        0 |       0 |       0 | 1-16
  programmingForumSchemas.ts    |       0 |        0 |       0 |       0 | 1-338
 frontend/src/utils             |   44.44 |      100 |      20 |   44.44 |
  test-accessibility.ts         |   44.44 |      100 |      20 |   44.44 | 7-17,20-31,34-38,41-45
--------------------------------|---------|----------|---------|---------|----------------------------------------------------------------

```