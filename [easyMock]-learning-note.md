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
- replay (record the state of the object and the to-be-invoked methods)
- verify (verify whether the method is invoked, and verify the invoke times)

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

## Notice

```
List<GroupSpaceDTO> mockGroupSpaceDTOList = mockGroupSpaceDTOList();
EasyMock.expect(spaceDeviceService.getGroupSpaceInfo(EasyMock.anyObject(List.class))).andReturn(mockGroupSpaceDTOList)

```
Above code tells following code should be invoked only one time
```
spaceDeviceService.getGroupSpaceInfo(queryParms);
```
Otherwise following exception will occur:
```
java.lang.AssertionError: 
  Unexpected method call IBFaceApiServiceImpl.getGroupSpaceInfo([com.alibaba.campus.api.iengine.query.aliyun.IBFaceSpaceDeviceQuery@6944e53e]):
    IBFaceApiServiceImpl.getGroupSpaceInfo(<any>): expected: 1, actual: 2
	at org.easymock.internal.MockInvocationHandler.invoke(MockInvocationHandler.java:44)
	at org.easymock.internal.ObjectMethodsFilter.invoke(ObjectMethodsFilter.java:94)
	at org.easymock.internal.ClassProxyFactory$MockMethodInterceptor.intercept(ClassProxyFactory.java:97)
```

If want to invoke more than 1 time, should add anyTimes():
```
EasyMock.expect(spaceDeviceService.getGroupSpaceInfo(EasyMock.anyObject(List.class))).andReturn(mockGroupSpaceDTOList).anyTimes();
```