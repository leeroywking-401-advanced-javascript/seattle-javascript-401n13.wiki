# Testing React
## Read

### [Static Rendering](https://airbnb.io/enzyme/docs/api/render.html)
```
Example Usage

import React from 'react';
import { render } from 'enzyme';
import PropTypes from 'prop-types';

describe('<Foo />', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });

  it('rendered the title', () => {
    const wrapper = render(<Foo title="unique" />);
    expect(wrapper.text()).to.contain('unique');
  });

  it('renders a div', () => {
    const wrapper = render(<div className="myClass" />);
    expect(wrapper.html()).to.contain('div');
  });

  it('can pass in context', () => {
    function SimpleComponent(props, context) {
      const { name } = context;
      return <div>{name}</div>;
    }
    SimpleComponent.contextTypes = {
      name: PropTypes.string,
    };

    const context = { name: 'foo' };
    const wrapper = render(<SimpleComponent />, { context });
    expect(wrapper.text()).to.equal('foo');
  });
});

```
### [Shallow Rendering](https://airbnb.io/enzyme/docs/api/shallow.html)
### [Full DOM rendering](https://airbnb.io/enzyme/docs/api/mount.html)
### [Snapshot rendering](https://jestjs.io/docs/en/snapshot-testing)
### [CD with aws pipeline](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)
### [More of the above but with cloud formation](https://medium.com/@kyle.galbraith/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)

## Skim
### [selenium](https://www.seleniumhq.org/)
### [web driver](https://webdriver.io/)
### [nightmare](http://www.nightmarejs.org/)

## Bookmark
### [styleguidist](https://react-styleguidist.js.org/docs/getting-started.html)
### [enzyme](https://airbnb.io/enzyme/docs/api/)
### [nightmare](http://www.nightmarejs.org/)
### [AWS](https://aws.amazon.com/)
