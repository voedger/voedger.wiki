[```golang
	t.Run("deploy embedded", func(t *testing.T) {
		testContentFS, err := fs.Sub(testContentFS, "testcontent")
		require.NoError(err)
		err = testApp.api.DeployStaticContent(testApp.ctx, "embedded", testContentFS)
		require.NoError(err)
		body := testApp.get("/static/embedded/test.txt")
		require.Equal([]byte("test file content\n"), body)
	})
```](https://github.com/voedger/voedger/blob/4286d5646acb088999040696b0de94f04d3a1a6a/pkg/ihttpimpl/impl_test.go#L55)