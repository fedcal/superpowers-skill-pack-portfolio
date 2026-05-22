# RED-GREEN-REFACTOR (esempi cross-language)

> Il ciclo TDD applicato a stack reali: Java/Spring, Python/FastAPI,
> TypeScript/Angular.

## Java + Spring Boot

### RED

```java
// CommentControllerTest.java
@WebMvcTest(CommentController.class)
class CommentControllerTest {
    @Autowired MockMvc mvc;
    @MockBean PostCommentUseCase useCase;

    @Test
    void shouldReturn201WhenValidComment() throws Exception {
        when(useCase.post(any())).thenReturn(new Comment(1L, "hi"));

        mvc.perform(post("/api/v1/articles/42/comments")
                .contentType(APPLICATION_JSON)
                .content("{\"content\":\"hi\"}"))
           .andExpect(status().isCreated());
    }
}
// → run mvn test → FAIL (CommentController doesn't exist)
```

### GREEN

```java
// CommentController.java (minimum to pass)
@RestController
@RequestMapping("/api/v1/articles/{id}/comments")
public class CommentController {
    private final PostCommentUseCase useCase;
    public CommentController(PostCommentUseCase u) { this.useCase = u; }

    @PostMapping
    @ResponseStatus(CREATED)
    Comment post(@PathVariable Long id, @RequestBody CommentRequest req) {
        return useCase.post(new CommentCommand(id, req.content()));
    }
}
// → run mvn test → PASS
```

### REFACTOR

```java
// Estrai mapping a CommentMapper se cresce
// Aggiungi @Valid + Bean Validation per req.content() not-empty
// → run mvn test → PASS (refactor safe)
```

## Python + FastAPI

### RED

```python
# tests/test_chat.py
def test_chat_endpoint_returns_200(client):
    r = client.post("/internal/ai/chat", json={"message": "hi"})
    assert r.status_code == 200
    assert "response" in r.json()
# → pytest → FAIL (endpoint doesn't exist)
```

### GREEN

```python
# app/api/chat.py (minimum)
@router.post("/internal/ai/chat")
async def chat(req: ChatRequest):
    return {"response": "hi back"}
# → pytest → PASS
```

### REFACTOR

```python
# Wire al ChatService reale + Pydantic ChatResponse
# Test rimane verde
```

## TypeScript + Angular

### RED

```ts
// auth.service.spec.ts
it('should return user on valid login', async () => {
    const service = TestBed.inject(AuthService);
    const httpMock = TestBed.inject(HttpTestingController);
    const promise = service.login('a@b.c', 'pw');
    httpMock.expectOne('/api/auth/login').flush({ token: 'jwt' });
    const user = await promise;
    expect(user.token).toBe('jwt');
});
// → npm test → FAIL (AuthService.login doesn't exist)
```

### GREEN

```ts
// auth.service.ts (minimum)
async login(email: string, password: string) {
    return firstValueFrom(this.http.post<User>('/api/auth/login', { email, password }));
}
// → npm test → PASS
```

### REFACTOR

```ts
// Estrai DTO + error handling + tokenStorage
// Test rimane verde
```

## Anti-patterns nel ciclo

- ❌ **GREEN over-engineered**: implementare full feature in 1 colpo per
  far passare 1 test → poi REFACTOR diventa "modifica feature"
- ❌ **Multiple test in RED**: scrivere 5 test failing insieme → quando passi
  GREEN non sai quale è guidato l'implementazione
- ❌ **REFACTOR con test rosso**: refactorare quando test fallisce → non sai se
  refactor è safe
