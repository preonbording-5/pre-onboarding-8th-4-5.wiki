## 댓글 리스트

`redux-toolkit`을 이용해 `createAsyncThunk` api를 호출했습니다.
각각의 댓글을 불러올 수 있는 CRUD 구현을 했습니다.

```tsx
export const getAllCommentsData = createAsyncThunk(
  'getAllCommentsData',
  async () => {
    const response = await getAllComments();
    return response.data;
  }
);

const initialState: dataType = {
  data: [{ author: '', content: '', createdAt: '', id: 0, profile_url: '' }],
};

const commentsSlice = createSlice({
  name: 'comments',
  initialState,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(getAllCommentsData.fulfilled, (state, action) => {
      state.data = action.payload;
    });
  },
});

export const {} = commentsSlice.actions;
export const commentsData = (state: RootState) => state.commentSlice.data;
export default commentsSlice.reducer;
```


<br/>

## dd

```tsx
```