## Basic

EasyMock, mock 2 different mock.

```
@Mock(type = MockType.NICE, name = "mock", fieldName = "someField")
private Collaborator mock;

@Mock(type = MockType.STRICT, name = "anotherMock", fieldName = "someOtherField")
private Collaborator anotherMock;
```

## Workflow for easyMock

the workflow of easyMock:
- mock
- record
- replay
- verify (verify whether the method is invoked)

## Spring easyMock

1. import the easymock into pom.xml
```
               <dependency>
			<groupId>org.easymock</groupId>
			<artifactId>easymock</artifactId>
                        <version>3.5.1</version>
		</dependency>
```
2. add the mocked beans at last, which will override the previous one
```
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = {	
        "classpath:dao.xml",
        "classpath:mock-dao.xml",
	"classpath:service.xml",
	"classpath:mock-service.xml"
})
```
3. use the bean as normal Spring bean
```
@Resource(name="ibFaceServiceImpl")
	private IBSpaceDeviceService mockSpaceDeviceService;
```
4. mock the data.
```
EasyMock.expect(xxx.xxxMethod()).andReturn(xxxx);
EasyMock.replay(xxx);
EasyMock.verify(xxx);
```