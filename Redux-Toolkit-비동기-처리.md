## 1. 댓글 리스트

`redux-toolkit`을 이용해 `createAsyncThunk` api를 호출했습니다.  
댓글을 불러오는 작업을 수행했습니다.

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

## 2. 페이지네이션

totalPage와 currentPage를 설정했습니다.

```tsx
const initialState: PageState = { totalPage: 1, currentPage: 1 };

const pageSlice = createSlice({
  name: 'page',
  initialState,
  reducers: {
    setTotalPage: (state, action: PayloadAction<{ totalPage: number }>) => {
      state.totalPage = action.payload.totalPage;
    },
    setCurrentPage: (state, action: PayloadAction<{ currentPage: number }>) => {
      state.currentPage = action.payload.currentPage;
    },
  },
});

export const { setTotalPage, setCurrentPage } = pageSlice.actions;
export const totalPage = (state: RootState) => state.pageSlice.totalPage;
export const currentPage = (state: RootState) => state.pageSlice.currentPage;
export default pageSlice.reducer;
```