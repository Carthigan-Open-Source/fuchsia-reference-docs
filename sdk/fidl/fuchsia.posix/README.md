<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.posix







## **ENUMS**

### Errno [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Errno}
Type: <code>int32</code>

*Defined in [fuchsia.posix/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=9)*

<p>POSIX style errnos.</p>
<p>See https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/errno.h.html for more information.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Errno.EPERM">
            <td><code>EPERM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOENT">
            <td><code>ENOENT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESRCH">
            <td><code>ESRCH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Errno.EINTR">
            <td><code>EINTR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Errno.EIO">
            <td><code>EIO</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENXIO">
            <td><code>ENXIO</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="Errno.E2BIG">
            <td><code>E2BIG</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOEXEC">
            <td><code>ENOEXEC</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADF">
            <td><code>EBADF</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECHILD">
            <td><code>ECHILD</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="Errno.EAGAIN">
            <td><code>EAGAIN</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOMEM">
            <td><code>ENOMEM</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="Errno.EACCES">
            <td><code>EACCES</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="Errno.EFAULT">
            <td><code>EFAULT</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTBLK">
            <td><code>ENOTBLK</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBUSY">
            <td><code>EBUSY</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="Errno.EEXIST">
            <td><code>EEXIST</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="Errno.EXDEV">
            <td><code>EXDEV</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENODEV">
            <td><code>ENODEV</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTDIR">
            <td><code>ENOTDIR</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="Errno.EISDIR">
            <td><code>EISDIR</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr><tr id="Errno.EINVAL">
            <td><code>EINVAL</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENFILE">
            <td><code>ENFILE</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="Errno.EMFILE">
            <td><code>EMFILE</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTTY">
            <td><code>ENOTTY</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="Errno.ETXTBSY">
            <td><code>ETXTBSY</code></td>
            <td><code>26</code></td>
            <td>
</td>
        </tr><tr id="Errno.EFBIG">
            <td><code>EFBIG</code></td>
            <td><code>27</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOSPC">
            <td><code>ENOSPC</code></td>
            <td><code>28</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESPIPE">
            <td><code>ESPIPE</code></td>
            <td><code>29</code></td>
            <td>
</td>
        </tr><tr id="Errno.EROFS">
            <td><code>EROFS</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="Errno.EMLINK">
            <td><code>EMLINK</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="Errno.EPIPE">
            <td><code>EPIPE</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="Errno.EDOM">
            <td><code>EDOM</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr><tr id="Errno.ERANGE">
            <td><code>ERANGE</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="Errno.EDEADLK">
            <td><code>EDEADLK</code></td>
            <td><code>35</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENAMETOOLONG">
            <td><code>ENAMETOOLONG</code></td>
            <td><code>36</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOLCK">
            <td><code>ENOLCK</code></td>
            <td><code>37</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOSYS">
            <td><code>ENOSYS</code></td>
            <td><code>38</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTEMPTY">
            <td><code>ENOTEMPTY</code></td>
            <td><code>39</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELOOP">
            <td><code>ELOOP</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOMSG">
            <td><code>ENOMSG</code></td>
            <td><code>42</code></td>
            <td>
</td>
        </tr><tr id="Errno.EIDRM">
            <td><code>EIDRM</code></td>
            <td><code>43</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECHRNG">
            <td><code>ECHRNG</code></td>
            <td><code>44</code></td>
            <td>
</td>
        </tr><tr id="Errno.EL2NSYNC">
            <td><code>EL2NSYNC</code></td>
            <td><code>45</code></td>
            <td>
</td>
        </tr><tr id="Errno.EL3HLT">
            <td><code>EL3HLT</code></td>
            <td><code>46</code></td>
            <td>
</td>
        </tr><tr id="Errno.EL3RST">
            <td><code>EL3RST</code></td>
            <td><code>47</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELNRNG">
            <td><code>ELNRNG</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="Errno.EUNATCH">
            <td><code>EUNATCH</code></td>
            <td><code>49</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOCSI">
            <td><code>ENOCSI</code></td>
            <td><code>50</code></td>
            <td>
</td>
        </tr><tr id="Errno.EL2HLT">
            <td><code>EL2HLT</code></td>
            <td><code>51</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADE">
            <td><code>EBADE</code></td>
            <td><code>52</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADR">
            <td><code>EBADR</code></td>
            <td><code>53</code></td>
            <td>
</td>
        </tr><tr id="Errno.EXFULL">
            <td><code>EXFULL</code></td>
            <td><code>54</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOANO">
            <td><code>ENOANO</code></td>
            <td><code>55</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADRQC">
            <td><code>EBADRQC</code></td>
            <td><code>56</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADSLT">
            <td><code>EBADSLT</code></td>
            <td><code>57</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBFONT">
            <td><code>EBFONT</code></td>
            <td><code>59</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOSTR">
            <td><code>ENOSTR</code></td>
            <td><code>60</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENODATA">
            <td><code>ENODATA</code></td>
            <td><code>61</code></td>
            <td>
</td>
        </tr><tr id="Errno.ETIME">
            <td><code>ETIME</code></td>
            <td><code>62</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOSR">
            <td><code>ENOSR</code></td>
            <td><code>63</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENONET">
            <td><code>ENONET</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOPKG">
            <td><code>ENOPKG</code></td>
            <td><code>65</code></td>
            <td>
</td>
        </tr><tr id="Errno.EREMOTE">
            <td><code>EREMOTE</code></td>
            <td><code>66</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOLINK">
            <td><code>ENOLINK</code></td>
            <td><code>67</code></td>
            <td>
</td>
        </tr><tr id="Errno.EADV">
            <td><code>EADV</code></td>
            <td><code>68</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESRMNT">
            <td><code>ESRMNT</code></td>
            <td><code>69</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECOMM">
            <td><code>ECOMM</code></td>
            <td><code>70</code></td>
            <td>
</td>
        </tr><tr id="Errno.EPROTO">
            <td><code>EPROTO</code></td>
            <td><code>71</code></td>
            <td>
</td>
        </tr><tr id="Errno.EMULTIHOP">
            <td><code>EMULTIHOP</code></td>
            <td><code>72</code></td>
            <td>
</td>
        </tr><tr id="Errno.EDOTDOT">
            <td><code>EDOTDOT</code></td>
            <td><code>73</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADMSG">
            <td><code>EBADMSG</code></td>
            <td><code>74</code></td>
            <td>
</td>
        </tr><tr id="Errno.EOVERFLOW">
            <td><code>EOVERFLOW</code></td>
            <td><code>75</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTUNIQ">
            <td><code>ENOTUNIQ</code></td>
            <td><code>76</code></td>
            <td>
</td>
        </tr><tr id="Errno.EBADFD">
            <td><code>EBADFD</code></td>
            <td><code>77</code></td>
            <td>
</td>
        </tr><tr id="Errno.EREMCHG">
            <td><code>EREMCHG</code></td>
            <td><code>78</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELIBACC">
            <td><code>ELIBACC</code></td>
            <td><code>79</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELIBBAD">
            <td><code>ELIBBAD</code></td>
            <td><code>80</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELIBSCN">
            <td><code>ELIBSCN</code></td>
            <td><code>81</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELIBMAX">
            <td><code>ELIBMAX</code></td>
            <td><code>82</code></td>
            <td>
</td>
        </tr><tr id="Errno.ELIBEXEC">
            <td><code>ELIBEXEC</code></td>
            <td><code>83</code></td>
            <td>
</td>
        </tr><tr id="Errno.EILSEQ">
            <td><code>EILSEQ</code></td>
            <td><code>84</code></td>
            <td>
</td>
        </tr><tr id="Errno.ERESTART">
            <td><code>ERESTART</code></td>
            <td><code>85</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESTRPIPE">
            <td><code>ESTRPIPE</code></td>
            <td><code>86</code></td>
            <td>
</td>
        </tr><tr id="Errno.EUSERS">
            <td><code>EUSERS</code></td>
            <td><code>87</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTSOCK">
            <td><code>ENOTSOCK</code></td>
            <td><code>88</code></td>
            <td>
</td>
        </tr><tr id="Errno.EDESTADDRREQ">
            <td><code>EDESTADDRREQ</code></td>
            <td><code>89</code></td>
            <td>
</td>
        </tr><tr id="Errno.EMSGSIZE">
            <td><code>EMSGSIZE</code></td>
            <td><code>90</code></td>
            <td>
</td>
        </tr><tr id="Errno.EPROTOTYPE">
            <td><code>EPROTOTYPE</code></td>
            <td><code>91</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOPROTOOPT">
            <td><code>ENOPROTOOPT</code></td>
            <td><code>92</code></td>
            <td>
</td>
        </tr><tr id="Errno.EPROTONOSUPPORT">
            <td><code>EPROTONOSUPPORT</code></td>
            <td><code>93</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESOCKTNOSUPPORT">
            <td><code>ESOCKTNOSUPPORT</code></td>
            <td><code>94</code></td>
            <td>
</td>
        </tr><tr id="Errno.EOPNOTSUPP">
            <td><code>EOPNOTSUPP</code></td>
            <td><code>95</code></td>
            <td>
</td>
        </tr><tr id="Errno.EPFNOSUPPORT">
            <td><code>EPFNOSUPPORT</code></td>
            <td><code>96</code></td>
            <td>
</td>
        </tr><tr id="Errno.EAFNOSUPPORT">
            <td><code>EAFNOSUPPORT</code></td>
            <td><code>97</code></td>
            <td>
</td>
        </tr><tr id="Errno.EADDRINUSE">
            <td><code>EADDRINUSE</code></td>
            <td><code>98</code></td>
            <td>
</td>
        </tr><tr id="Errno.EADDRNOTAVAIL">
            <td><code>EADDRNOTAVAIL</code></td>
            <td><code>99</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENETDOWN">
            <td><code>ENETDOWN</code></td>
            <td><code>100</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENETUNREACH">
            <td><code>ENETUNREACH</code></td>
            <td><code>101</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENETRESET">
            <td><code>ENETRESET</code></td>
            <td><code>102</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECONNABORTED">
            <td><code>ECONNABORTED</code></td>
            <td><code>103</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECONNRESET">
            <td><code>ECONNRESET</code></td>
            <td><code>104</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOBUFS">
            <td><code>ENOBUFS</code></td>
            <td><code>105</code></td>
            <td>
</td>
        </tr><tr id="Errno.EISCONN">
            <td><code>EISCONN</code></td>
            <td><code>106</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTCONN">
            <td><code>ENOTCONN</code></td>
            <td><code>107</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESHUTDOWN">
            <td><code>ESHUTDOWN</code></td>
            <td><code>108</code></td>
            <td>
</td>
        </tr><tr id="Errno.ETOOMANYREFS">
            <td><code>ETOOMANYREFS</code></td>
            <td><code>109</code></td>
            <td>
</td>
        </tr><tr id="Errno.ETIMEDOUT">
            <td><code>ETIMEDOUT</code></td>
            <td><code>110</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECONNREFUSED">
            <td><code>ECONNREFUSED</code></td>
            <td><code>111</code></td>
            <td>
</td>
        </tr><tr id="Errno.EHOSTDOWN">
            <td><code>EHOSTDOWN</code></td>
            <td><code>112</code></td>
            <td>
</td>
        </tr><tr id="Errno.EHOSTUNREACH">
            <td><code>EHOSTUNREACH</code></td>
            <td><code>113</code></td>
            <td>
</td>
        </tr><tr id="Errno.EALREADY">
            <td><code>EALREADY</code></td>
            <td><code>114</code></td>
            <td>
</td>
        </tr><tr id="Errno.EINPROGRESS">
            <td><code>EINPROGRESS</code></td>
            <td><code>115</code></td>
            <td>
</td>
        </tr><tr id="Errno.ESTALE">
            <td><code>ESTALE</code></td>
            <td><code>116</code></td>
            <td>
</td>
        </tr><tr id="Errno.EUCLEAN">
            <td><code>EUCLEAN</code></td>
            <td><code>117</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTNAM">
            <td><code>ENOTNAM</code></td>
            <td><code>118</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENAVAIL">
            <td><code>ENAVAIL</code></td>
            <td><code>119</code></td>
            <td>
</td>
        </tr><tr id="Errno.EISNAM">
            <td><code>EISNAM</code></td>
            <td><code>120</code></td>
            <td>
</td>
        </tr><tr id="Errno.EREMOTEIO">
            <td><code>EREMOTEIO</code></td>
            <td><code>121</code></td>
            <td>
</td>
        </tr><tr id="Errno.EDQUOT">
            <td><code>EDQUOT</code></td>
            <td><code>122</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOMEDIUM">
            <td><code>ENOMEDIUM</code></td>
            <td><code>123</code></td>
            <td>
</td>
        </tr><tr id="Errno.EMEDIUMTYPE">
            <td><code>EMEDIUMTYPE</code></td>
            <td><code>124</code></td>
            <td>
</td>
        </tr><tr id="Errno.ECANCELED">
            <td><code>ECANCELED</code></td>
            <td><code>125</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOKEY">
            <td><code>ENOKEY</code></td>
            <td><code>126</code></td>
            <td>
</td>
        </tr><tr id="Errno.EKEYEXPIRED">
            <td><code>EKEYEXPIRED</code></td>
            <td><code>127</code></td>
            <td>
</td>
        </tr><tr id="Errno.EKEYREVOKED">
            <td><code>EKEYREVOKED</code></td>
            <td><code>128</code></td>
            <td>
</td>
        </tr><tr id="Errno.EKEYREJECTED">
            <td><code>EKEYREJECTED</code></td>
            <td><code>129</code></td>
            <td>
</td>
        </tr><tr id="Errno.EOWNERDEAD">
            <td><code>EOWNERDEAD</code></td>
            <td><code>130</code></td>
            <td>
</td>
        </tr><tr id="Errno.ENOTRECOVERABLE">
            <td><code>ENOTRECOVERABLE</code></td>
            <td><code>131</code></td>
            <td>
</td>
        </tr><tr id="Errno.ERFKILL">
            <td><code>ERFKILL</code></td>
            <td><code>132</code></td>
            <td>
</td>
        </tr><tr id="Errno.EHWPOISON">
            <td><code>EHWPOISON</code></td>
            <td><code>133</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="EDEADLOCK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=149">EDEADLOCK</a></td>
            
            <td><p><code>EDEADLOCK</code> is aliased to <code>EDEADLK</code>.</p>

</td>
        </tr>
    <tr id="ENOTSUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=151">ENOTSUP</a></td>
            
            <td><p><code>ENOTSUP</code> is aliased to <code>EOPNOTSUPP</code>.</p>

</td>
        </tr>
    <tr id="EWOULDBLOCK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.posix/error.fidl;l=147">EWOULDBLOCK</a></td>
            
            <td><p><code>EWOULDBLOCK</code> is aliased to <code>EAGAIN</code>.</p>

</td>
        </tr>
    
</table>



