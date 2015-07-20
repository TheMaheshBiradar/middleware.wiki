Java 8  provides an alternative to the java.util.Date and Calendar classes  in Java SE.
Cxf codegen plugin generates  "XMLGregorianCalendar" java type for xs:date schema type and jax-b automtically marshal and unmarshal between XMLGregorianCalendar and xs:date.
Java 8 has introduced the java.time package which contains all the classes related to date, time ,date time , time zone . It also takes care of drawbacks of java.util.Date .
If you generate the classed with xs:date then it would result in to some thing like this.



1

To generate java.time.LocalDate ,  We can provide mapping via XmlAdapters and custom jax-b bindings.

Step 1:  Write custom XmlAdapter as mentioned below.

[code language="java"]
package com.taggy.adapter;

import java.time.LocalDate;

import javax.xml.bind.annotation.adapters.XmlAdapter;

public class LocalDateAdapter extends XmlAdapter&lt;String, LocalDate&gt;{

@Override
public LocalDate unmarshal(String inputDate) throws Exception {
return LocalDate.parse(inputDate);
}

@Override
public String marshal(LocalDate inputDate) throws Exception {
return inputDate.toString();
}

}
[/code]


Step 2:  Write custom bindings.xml file to override the default jax-b bindings behavior

[code language="xml"]
&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;
&lt;jaxb:bindings
xmlns:jaxb="http://java.sun.com/xml/ns/jaxb" xmlns:xs="http://www.w3.org/2001/XMLSchema"
xmlns:xjc="http://java.sun.com/xml/ns/jaxb/xjc"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:annox="http://annox.dev.java.net"
xmlns:tns="http://esb.tsf.ab.com/enterprise/message"
xsi:schemaLocation="http://java.sun.com/xml/ns/jaxb http://java.sun.com/xml/ns/jaxb/bindingschema_2_0.xsd"
jaxb:extensionBindingPrefixes="xjc annox"
version="2.1"&gt;

&lt;jaxb:globalBindings&gt;
&lt;xjc:serializable uid="7702" /&gt;
&lt;xjc:javaType adapter="com.taggy.adapter.LocalDateAdapter"
name="java.time.LocalDate" xmlType="xs:date" /&gt;
&lt;/jaxb:globalBindings&gt;

&lt;/jaxb:bindings&gt;
[/code]
Step 3 .Configure cxf-codegen plugin to execute custom-bindings file as .

[code language="xml"]
 &lt;plugin&gt;
 
 &lt;groupId&gt;org.apache.cxf&lt;/groupId&gt;
 &lt;artifactId&gt;cxf-codegen-plugin&lt;/artifactId&gt;
 &lt;version&gt;3.0.2&lt;/version&gt;
 &lt;dependencies&gt;
 &lt;dependency&gt;
 &lt;groupId&gt;org.jvnet.jaxb2_commons&lt;/groupId&gt;
 &lt;artifactId&gt;jaxb2-basics&lt;/artifactId&gt;
 &lt;version&gt;0.6.4&lt;/version&gt;
 &lt;/dependency&gt;
 &lt;/dependencies&gt;
 &lt;executions&gt;
 &lt;execution&gt;
 &lt;id&gt;generate-sources&lt;/id&gt;
 &lt;phase&gt;generate-sources&lt;/phase&gt;
 &lt;configuration&gt;
 &lt;sourceRoot&gt;${project.build.directory}/generated/cxf&lt;/sourceRoot&gt;
 &lt;wsdlOptions&gt;
 &lt;wsdlOption&gt;
 &lt;wsdl&gt;${project.build.directory}/com/taggy/services/authentication/1.0/wsdl/employeeservice.wsdl&lt;/wsdl&gt;
 &lt;bindingFiles&gt;
 &lt;bindingFile&gt;${project.build.directory}/com/taggy/services/authentication/1.0/wsdl/bindings.xml&lt;/bindingFile&gt;
 &lt;/bindingFiles&gt;
 &lt;/wsdlOption&gt;
 &lt;/wsdlOptions&gt;
 &lt;/configuration&gt;
 &lt;goals&gt;
 &lt;goal&gt;wsdl2java&lt;/goal&gt;
 &lt;/goals&gt;
 &lt;/execution&gt;
 &lt;/executions&gt;
&lt;/plugin&gt;[/code]
4. Here is entire project structure.

2

5. Once you run pom.xml then jax-b classes will be generated and Employee class will be generated as

3

Entire code is available at github code.

Thanks!