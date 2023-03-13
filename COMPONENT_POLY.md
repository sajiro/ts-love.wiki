### COMPONENT
```
<Text as="h1" size="sm">SAMPLE</Text>
<Text as="label"  htmlFor="someId" size="sm">Label</Text>
```
```
type TextOwnProps<E extends React.ElementType> = {
  size: 'sm' | 'md';
  color?: 'primary' | 'secondary';
  children: React.ReactNode;
  as?: E;
};
type textProps<E extends React.ElementType> = TextOwnProps<E> &
  Omit<React.ComponentProps<E>, keyof TextOwnProps<E>>;

export const Text = <E extends React.ElementType = 'div'>({
  size,
  color,
  children,
  as,
}: textProps<E>) => {
  const Component = as || 'div';
  // eslint-disable-next-line no-console
  console.log(size, color, children, as);
  return <Component className={size + '' + color}>{children}</Component>;
};

```

### BUTTON COMPONENT EXTENDED
```
type ButtonProp = {
  variant: 'primary' | 'secondary'
children: string; // accept only string and not a div or other element
} & Omit<React.ComponentProps<'button'>, 'children'>
//React.ComponentProps<'button'> - original all props of button

export const CustomButton = ({variant, children, ...rest}: ButtonProp) =>{
  return (
    <button className={variant} {...rest}> {children}</button>
  )
}

<CustomButton variant='primary' onClick={()=> console.log('clicked' )}>PRimary button</CustomButton>
```

## POSITION PPROPS USING UNION EXLUDE
```
type Horizontal = 'right' | 'left' | 'center'
type Vertical = 'top' | 'center' | 'bottom'


type positionProps = {
  variant: | Exclude<`${Vertical}-${Horizontal}`, 'center-center'> | 'center'
}

const variable: positionProps["variant"] = "bottom-right";


```

## PRESTRICT PROPS OF COMPONENT
### if isNEgative is there isPOsitive should not be allowed

```
type RandomNUmberType = {
  value: number;
};

type PositiveNumber = RandomNUmberType & {
  isPositive: boolean;
  isNegative?: never;
};

type NegativeNumber = RandomNUmberType & {
  isNegative: boolean;
  isPositive?: never;
};

type randomNumberProps = PositiveNumber | NegativeNumber;

export const RandomNumber = ({ isPositive, isNegative }: randomNumberProps) => {
  return <div>{`${isPositive} + ${isNegative}`}</div>;
};

export const RandomNumberCompo = () => {
  return <RandomNumber value={1} isNegative  />;
};
```