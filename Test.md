```

// if you are getting error on use state 
<img width="518" alt="image" src="https://user-images.githubusercontent.com/2696350/219490219-cec22fe7-f3a1-4cf5-843c-739219ee1fc4.png">

 //useStateMock.mockReturnValueOnce([selectedValueMock, jest.fn()]);
 

describe('PricingOptionButton', () => {
  const onPressMock = jest.fn();
  const props = {
    title: 'Option A',
    subText: 'Some subtext',
    memberPays: 10,
    value: 1,
    onPress: onPressMock,
    isSelected: false,
    isSkeleton: false,
    testID: 'pricing-option-button',
  };

  afterEach(() => {
    jest.resetAllMocks();
  });

  it('renders correctly', () => {
    const tree = renderer.create(<PricingOptionButton {...props} />).toJSON();
    expect(tree).toMatchSnapshot();
  });

  it('calls onPress function when pressed', () => {
    const component = renderer.create(<PricingOptionButton {...props} />);
    const button = component.root.find(
      (node) => node.props.testID === 'pricing-option-button-1'
    );
    button.props.onPress();
    expect(onPressMock).toHaveBeenCalledWith(1);
  });

  it('applies active styles when isSelected is true', () => {
    const component = renderer.create(
      <PricingOptionButton {...props} isSelected={true} />
    );
    const button = component.root.find(
      (node) => node.props.testID === 'pricing-option-button-1'
    );
    expect(button.props.style).toContainEqual({
      backgroundColor: 'blue',
    });
  });

  it('applies skeleton styles when isSkeleton is true', () => {
    const component = renderer.create(
      <PricingOptionButton {...props} isSkeleton={true} />
    );
    const title = component.root.find(
      (node) => node.props.testID === 'pricing-option-button-title'
    );
    expect(title.props.style).toContainEqual({
      backgroundColor: 'lightgray',
    });
  });
});
```